<template>
  <div
    id="WebViewer"
    ref="viewer"
    style="
      width: 600px;
      height: 600px;
      display: flex;
      flex-direction: column;
      background: #eceff1;
    "
  >
    <!-- Barra de acciones 100% propia -->
    <div class="wv-toolbar">
      <q-btn
        dense
        flat
        round
        color="primary"
        icon="remove"
        :disable="loading || !pdfDoc"
        @click="zoomOut"
      >
        <q-tooltip>Alejar</q-tooltip>
      </q-btn>
      <div class="wv-zoom">{{ Math.round(scale * 100) }}%</div>
      <q-btn
        dense
        flat
        round
        color="primary"
        icon="add"
        :disable="loading || !pdfDoc"
        @click="zoomIn"
      >
        <q-tooltip>Acercar</q-tooltip>
      </q-btn>
      <q-separator vertical spaced />
      <div v-if="numPages" class="wv-pagecount">
        {{ numPages }} {{ numPages === 1 ? "página" : "páginas" }}
      </div>

      <q-space />

      <q-btn
        dense
        flat
        color="primary"
        icon="download"
        label="Descargar"
        :disable="!objectUrl"
        @click="descargar"
      />
      <q-btn
        dense
        flat
        color="primary"
        icon="table_chart"
        label="Exportar Excel"
        @click="$emit('exportExcel')"
      />
      <q-btn
        dense
        flat
        color="primary"
        icon="print"
        label="Imprimir"
        :disable="!objectUrl"
        @click="imprimir"
      />
      <q-btn
        v-if="closable"
        dense
        flat
        color="negative"
        icon="close"
        label="Cerrar"
        @click="$emit('closePdf')"
      />
    </div>

    <!-- Area de paginas renderizadas con pdf.js -->
    <div ref="pages" class="wv-pages-container">
      <div v-if="loading" class="wv-overlay">
        <q-spinner color="primary" size="42px" />
        <div class="wv-overlay-text">Cargando documento...</div>
      </div>
      <div v-else-if="errorMsg" class="wv-overlay">
        <q-icon name="error_outline" size="42px" color="negative" />
        <div class="wv-overlay-text">{{ errorMsg }}</div>
      </div>
      <div ref="canvasHost" class="wv-canvas-host"></div>
    </div>
  </div>
</template>

<script>
import { ref, markRaw } from "vue";
import * as pdfjsLib from "pdfjs-dist/legacy/build/pdf";

// El worker se sirve desde public/ (mismo origen que la app en prod)
pdfjsLib.GlobalWorkerOptions.workerSrc = `${process.env.publicPath}/pdfjs/pdf.worker.min.js`;

export default {
  name: "webViewer",
  emits: ["exportExcel", "printPdf", "closePdf"],
  data: function () {
    return {
      confirmPrint: false,
      objectUrl: null,
      pdfDoc: null,
      loadingTask: null,
      printIframe: null,
      numPages: 0,
      scale: 1,
      wait: false,
      closable: true,
      filename: "reporte.pdf",
      loading: false,
      errorMsg: "",
      renderToken: 0,
    };
  },
  setup() {
    const viewer = ref(null);
    return {
      viewer,
    };
  },
  methods: {
    base64ToBlob(base64) {
      const binaryString = window.atob(base64);
      const len = binaryString.length;
      const bytes = new Uint8Array(len);
      for (let i = 0; i < len; ++i) {
        bytes[i] = binaryString.charCodeAt(i);
      }
      return new Blob([bytes], { type: "application/pdf" });
    },
    async until(conditionFunction) {
      const poll = (resolve) => {
        if (conditionFunction()) resolve();
        else setTimeout((_) => poll(resolve), 400);
      };
      return new Promise(poll);
    },
    async showpdf(filePath, zoom, wait = false, closable = true, base64) {
      // Limpia cualquier documento anterior (tambien cancela render en curso)
      this.disposeViewer();

      this.wait = wait;
      this.closable = closable;
      this.confirmPrint = false;
      this.scale = zoom ? zoom : 0.7;
      this.loading = true;
      this.errorMsg = "";

      const token = ++this.renderToken;

      try {
        let blob;
        if (base64) {
          blob = this.base64ToBlob(base64);
          this.filename = "REPORTE SCEN.pdf";
        } else {
          const url = `${process.env.apiPath}/pdfreports/loadPDF/${filePath}`;
          const res = await fetch(url);
          if (!res.ok) throw new Error(`HTTP ${res.status}`);
          blob = await res.blob();
          const last = String(filePath).split("/").pop() || "reporte";
          this.filename = last.toLowerCase().endsWith(".pdf")
            ? last
            : `${last}.pdf`;
        }
        if (token !== this.renderToken) return;

        // El blob se guarda para descargar/imprimir el PDF original (vectorial)
        this.objectUrl = URL.createObjectURL(blob);
        const data = new Uint8Array(await blob.arrayBuffer());
        if (token !== this.renderToken) return;

        const loadingTask = pdfjsLib.getDocument({ data });
        const doc = await loadingTask.promise;
        if (token !== this.renderToken) {
          try {
            doc.destroy();
          } catch (e) {
            /* noop */
          }
          return;
        }
        // markRaw: pdf.js usa campos privados de clase (#pagePromises, etc.) que
        // se rompen si Vue envuelve el objeto en un proxy reactivo. Nunca guardar
        // el documento/loadingTask de pdf.js reactivos.
        this.pdfDoc = markRaw(doc);
        this.loadingTask = markRaw(loadingTask);

        this.numPages = this.pdfDoc.numPages;
        this.loading = false;
        await this.$nextTick();
        await this.renderAll(token);
      } catch (e) {
        if (token === this.renderToken) {
          this.loading = false;
          this.errorMsg = "No se pudo cargar el documento. Intente nuevamente.";
        }
        // eslint-disable-next-line no-console
        console.error("webViewer: error al cargar el PDF", e);
      }
    },
    async renderAll(token) {
      const host = this.$refs.canvasHost;
      if (!host || !this.pdfDoc) return;
      host.innerHTML = "";
      const dpr = window.devicePixelRatio || 1;

      for (let n = 1; n <= this.numPages; n++) {
        if (token !== this.renderToken) return;
        const page = await this.pdfDoc.getPage(n);
        if (token !== this.renderToken) return;

        const viewport = page.getViewport({ scale: this.scale });
        const canvas = document.createElement("canvas");
        canvas.className = "wv-page";
        const ctx = canvas.getContext("2d");
        canvas.width = Math.floor(viewport.width * dpr);
        canvas.height = Math.floor(viewport.height * dpr);
        canvas.style.width = `${Math.floor(viewport.width)}px`;
        canvas.style.height = `${Math.floor(viewport.height)}px`;
        host.appendChild(canvas);

        await page.render({
          canvasContext: ctx,
          viewport,
          transform: dpr !== 1 ? [dpr, 0, 0, dpr, 0, 0] : null,
        }).promise;
      }
    },
    async setScale(s) {
      if (!this.pdfDoc) return;
      this.scale = Math.min(Math.max(s, 0.25), 4);
      await this.renderAll(this.renderToken);
    },
    zoomIn() {
      this.setScale(this.scale * 1.25);
    },
    zoomOut() {
      this.setScale(this.scale / 1.25);
    },
    descargar() {
      if (!this.objectUrl) return;
      const a = document.createElement("a");
      a.href = this.objectUrl;
      a.download = this.filename || "reporte.pdf";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    },
    async imprimir() {
      if (!this.objectUrl) return;
      // Mismo contrato de siempre: con wait, primero corre la logica de la
      // pantalla (emit printPdf) y solo imprime si confirmPrint != "false".
      if (this.wait) {
        this.$emit("printPdf");
        await this.until((_) => this.confirmPrint);
        if (this.confirmPrint == "false") {
          return;
        }
      }
      this.printFrame();
      this.confirmPrint = false;
    },
    printFrame() {
      if (!this.objectUrl) return;
      // Imprime el PDF original en un iframe oculto (calidad vectorial).
      // Solo se dispara desde el boton custom, nunca desde una barra nativa.
      if (this.printIframe && this.printIframe.parentNode) {
        this.printIframe.parentNode.removeChild(this.printIframe);
        this.printIframe = null;
      }
      const iframe = document.createElement("iframe");
      iframe.style.position = "fixed";
      iframe.style.right = "0";
      iframe.style.bottom = "0";
      iframe.style.width = "0";
      iframe.style.height = "0";
      iframe.style.border = "0";
      iframe.src = this.objectUrl;
      iframe.onload = () => {
        try {
          iframe.contentWindow.focus();
          iframe.contentWindow.print();
        } catch (e) {
          // eslint-disable-next-line no-console
          console.error("webViewer: no se pudo imprimir", e);
          if (this.objectUrl) window.open(this.objectUrl, "_blank");
        }
      };
      document.body.appendChild(iframe);
      this.printIframe = iframe;
    },
    // Libera recursos y limpia el visor (cancela cualquier render en curso)
    disposeViewer() {
      this.renderToken++;
      this.loading = false;
      this.errorMsg = "";
      this.numPages = 0;
      if (this.$refs.canvasHost) {
        this.$refs.canvasHost.innerHTML = "";
      }
      if (this.pdfDoc) {
        try {
          this.pdfDoc.destroy();
        } catch (e) {
          /* noop */
        }
        this.pdfDoc = null;
      }
      if (this.loadingTask) {
        try {
          this.loadingTask.destroy();
        } catch (e) {
          /* noop */
        }
        this.loadingTask = null;
      }
      if (this.objectUrl) {
        URL.revokeObjectURL(this.objectUrl);
        this.objectUrl = null;
      }
      if (this.printIframe && this.printIframe.parentNode) {
        this.printIframe.parentNode.removeChild(this.printIframe);
        this.printIframe = null;
      }
    },
  },
  beforeUnmount() {
    this.disposeViewer();
  },
};
</script>

<style scoped>
.wv-toolbar {
  display: flex;
  align-items: center;
  gap: 2px;
  padding: 4px 8px;
  background: #ffffff;
  border-bottom: 1px solid #e0e0e0;
  flex: 0 0 auto;
}
.wv-zoom {
  min-width: 46px;
  text-align: center;
  font-size: 13px;
  color: #555;
}
.wv-pagecount {
  font-size: 13px;
  color: #777;
  padding: 0 6px;
}
.wv-pages-container {
  position: relative;
  flex: 1 1 auto;
  overflow: auto;
  background: #e4e7ea;
}
.wv-canvas-host {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 16px;
}
.wv-canvas-host >>> .wv-page {
  background: #fff;
  box-shadow: 0 1px 6px rgba(0, 0, 0, 0.25);
}
.wv-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #555;
  z-index: 1;
}
.wv-overlay-text {
  font-size: 14px;
}
</style>
