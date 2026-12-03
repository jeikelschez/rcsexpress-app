<template>
  <div
    id="WebViewer"
    ref="viewer"
    :class="{ 'wv-fullscreen': isFullscreen }"
    style="
      width: 600px;
      height: 600px;
      display: flex;
      flex-direction: column;
      background: #eceff1;
    "
  >
    <!-- Barra de acciones 100% propia (solo iconos + tooltip) -->
    <div class="wv-toolbar">
      <!-- Zoom -->
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="zoom_out"
        :disable="loading || !pdfDoc"
        @click="zoomOut"
      >
        <q-tooltip class="wv-tt">Alejar</q-tooltip>
      </q-btn>
      <div class="wv-zoom" @click="fitWidth">{{ Math.round(scale * 100) }}%</div>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="zoom_in"
        :disable="loading || !pdfDoc"
        @click="zoomIn"
      >
        <q-tooltip class="wv-tt">Acercar</q-tooltip>
      </q-btn>

      <q-separator vertical spaced />

      <!-- Ajuste / rotar -->
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="aspect_ratio"
        :disable="loading || !pdfDoc"
        @click="fitWidth"
      >
        <q-tooltip class="wv-tt">Ajustar al ancho</q-tooltip>
      </q-btn>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="fit_screen"
        :disable="loading || !pdfDoc"
        @click="fitPage"
      >
        <q-tooltip class="wv-tt">Ajustar a la página</q-tooltip>
      </q-btn>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="rotate_right"
        :disable="loading || !pdfDoc"
        @click="rotate"
      >
        <q-tooltip class="wv-tt">Rotar</q-tooltip>
      </q-btn>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        :icon="isFullscreen ? 'fullscreen_exit' : 'fullscreen'"
        @click="toggleFullscreen"
      >
        <q-tooltip class="wv-tt">
          {{ isFullscreen ? "Salir de pantalla completa" : "Pantalla completa" }}
        </q-tooltip>
      </q-btn>

      <q-separator vertical spaced />

      <!-- Navegacion de paginas -->
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="keyboard_arrow_up"
        :disable="loading || !pdfDoc || currentPage <= 1"
        @click="prevPage"
      >
        <q-tooltip class="wv-tt">Página anterior</q-tooltip>
      </q-btn>
      <div v-if="numPages" class="wv-pagecount">
        {{ currentPage }} / {{ numPages }}
      </div>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="keyboard_arrow_down"
        :disable="loading || !pdfDoc || currentPage >= numPages"
        @click="nextPage"
      >
        <q-tooltip class="wv-tt">Página siguiente</q-tooltip>
      </q-btn>

      <q-space />

      <!-- Acciones -->
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="download"
        :disable="!objectUrl"
        @click="descargar"
      >
        <q-tooltip class="wv-tt">Descargar</q-tooltip>
      </q-btn>
      <q-btn
        dense
        flat
        round
        size="md"
        color="green-7"
        icon="grid_on"
        @click="$emit('exportExcel')"
      >
        <q-tooltip class="wv-tt">Exportar Excel</q-tooltip>
      </q-btn>
      <q-btn
        dense
        flat
        round
        size="md"
        color="grey-8"
        icon="print"
        :disable="!objectUrl"
        @click="imprimir"
      >
        <q-tooltip class="wv-tt">Imprimir</q-tooltip>
      </q-btn>
      <q-btn
        v-if="closable"
        dense
        flat
        round
        size="md"
        color="negative"
        icon="close"
        @click="$emit('closePdf')"
      >
        <q-tooltip class="wv-tt">Cerrar</q-tooltip>
      </q-btn>
    </div>

    <!-- Area de paginas renderizadas con pdf.js -->
    <div
      ref="pages"
      class="wv-pages-container"
      @scroll="onScroll"
      @wheel="onWheel"
    >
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
      currentPage: 1,
      scale: 1,
      rotation: 0,
      isFullscreen: false,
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

      // zoom === "fit" (o 0): abrir ajustado al ancho una vez cargado el PDF.
      // Cualquier otro valor numerico se respeta tal cual (lo manda la pantalla).
      const wantFit = zoom === "fit" || zoom === 0;
      this.wait = wait;
      this.closable = closable;
      this.confirmPrint = false;
      this.scale = wantFit ? 0.7 : zoom ? zoom : 0.7;
      this._fitOnLoad = wantFit;
      this.rotation = 0;
      this.currentPage = 1;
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
        if (this._fitOnLoad) {
          // fitWidth calcula la escala segun el ancho y re-dibuja (layoutPages)
          await this.fitWidth();
        } else {
          await this.layoutPages(token);
        }
      } catch (e) {
        if (token === this.renderToken) {
          this.loading = false;
          this.errorMsg = "No se pudo cargar el documento. Intente nuevamente.";
        }
        // eslint-disable-next-line no-console
        console.error("webViewer: error al cargar el PDF", e);
      }
    },
    // Crea un contenedor por pagina (vacio) y renderiza solo las que entran en
    // pantalla (IntersectionObserver). Asi un PDF de muchas paginas no revienta
    // el limite de memoria de canvas del navegador.
    async layoutPages(token) {
      const host = this.$refs.canvasHost;
      if (!host || !this.pdfDoc) return;
      this.teardownObserver();
      host.innerHTML = "";

      // Tamano base segun la pagina 1 (los reportes suelen ser uniformes);
      // si alguna difiere, se corrige al renderizarla.
      const base = (await this.pdfDoc.getPage(1)).getViewport({
        scale: this.scale,
        rotation: this.rotation,
      });
      if (token !== this.renderToken) return;

      for (let n = 1; n <= this.numPages; n++) {
        const wrap = document.createElement("div");
        wrap.className = "wv-page-wrap";
        wrap.dataset.page = n;
        wrap.dataset.rendered = "0";
        wrap.style.width = `${Math.floor(base.width)}px`;
        wrap.style.height = `${Math.floor(base.height)}px`;
        host.appendChild(wrap);
      }

      this._io = new IntersectionObserver(
        (entries) => {
          if (token !== this.renderToken) return;
          entries.forEach((e) => {
            if (e.isIntersecting) this.renderPage(e.target, token);
            else this.clearPage(e.target);
          });
        },
        { root: this.$refs.pages, rootMargin: "300px 0px" }
      );
      host
        .querySelectorAll(".wv-page-wrap")
        .forEach((w) => this._io.observe(w));
    },
    async renderPage(wrap, token) {
      if (!wrap || wrap.dataset.rendered === "1") return;
      if (token !== this.renderToken) return;
      const n = Number(wrap.dataset.page);
      wrap.dataset.rendered = "1"; // marca antes del await para no duplicar
      try {
        const page = await this.pdfDoc.getPage(n);
        if (token !== this.renderToken) return;
        const dpr = window.devicePixelRatio || 1;
        const viewport = page.getViewport({
          scale: this.scale,
          rotation: this.rotation,
        });
        wrap.style.width = `${Math.floor(viewport.width)}px`;
        wrap.style.height = `${Math.floor(viewport.height)}px`;
        const canvas = document.createElement("canvas");
        canvas.className = "wv-page";
        const ctx = canvas.getContext("2d");
        canvas.width = Math.floor(viewport.width * dpr);
        canvas.height = Math.floor(viewport.height * dpr);
        canvas.style.width = `${Math.floor(viewport.width)}px`;
        canvas.style.height = `${Math.floor(viewport.height)}px`;
        wrap.appendChild(canvas);
        await page.render({
          canvasContext: ctx,
          viewport,
          transform: dpr !== 1 ? [dpr, 0, 0, dpr, 0, 0] : null,
        }).promise;
      } catch (e) {
        wrap.dataset.rendered = "0";
        // eslint-disable-next-line no-console
        console.error("webViewer: error al renderizar pagina", e);
      }
    },
    // Libera el canvas de una pagina que salio de pantalla (ahorra memoria)
    clearPage(wrap) {
      if (!wrap || wrap.dataset.rendered === "0") return;
      wrap.dataset.rendered = "0";
      const c = wrap.querySelector("canvas");
      if (c) {
        c.width = 0;
        c.height = 0;
        c.remove();
      }
    },
    teardownObserver() {
      if (this._io) {
        this._io.disconnect();
        this._io = null;
      }
    },
    async setScale(s) {
      if (!this.pdfDoc) return;
      this.scale = Math.min(Math.max(s, 0.25), 4);
      await this.layoutPages(this.renderToken);
    },
    zoomIn() {
      this.setScale(this.scale * 1.25);
    },
    zoomOut() {
      this.setScale(this.scale / 1.25);
    },
    // Zoom con la rueda del raton manteniendo Ctrl
    onWheel(e) {
      if (!e.ctrlKey) return;
      e.preventDefault();
      if (e.deltaY < 0) this.zoomIn();
      else this.zoomOut();
    },
    // Escala de pagina 1 (scale 1) con la rotacion actual, para los "fit"
    async firstPageViewport() {
      const page = await this.pdfDoc.getPage(1);
      return page.getViewport({ scale: 1, rotation: this.rotation });
    },
    async fitWidth() {
      if (!this.pdfDoc) return;
      const host = this.$refs.pages;
      const vp = await this.firstPageViewport();
      // -40: padding del contenedor + barra de scroll
      const avail = host.clientWidth - 40;
      if (avail > 0) this.setScale(avail / vp.width);
    },
    async fitPage() {
      if (!this.pdfDoc) return;
      const host = this.$refs.pages;
      const vp = await this.firstPageViewport();
      const availW = host.clientWidth - 40;
      const availH = host.clientHeight - 40;
      if (availW > 0 && availH > 0) {
        this.setScale(Math.min(availW / vp.width, availH / vp.height));
      }
    },
    rotate() {
      this.rotation = (this.rotation + 90) % 360;
      this.layoutPages(this.renderToken);
    },
    toggleFullscreen() {
      const el = this.$refs.viewer;
      const doc = document;
      const isFs =
        doc.fullscreenElement || doc.webkitFullscreenElement || null;
      if (!isFs) {
        const req =
          el.requestFullscreen ||
          el.webkitRequestFullscreen ||
          el.msRequestFullscreen;
        if (req) req.call(el);
      } else {
        const exit = doc.exitFullscreen || doc.webkitExitFullscreen;
        if (exit) exit.call(doc);
      }
    },
    onFullscreenChange() {
      const fsEl =
        document.fullscreenElement || document.webkitFullscreenElement || null;
      this.isFullscreen = fsEl === this.$refs.viewer;
      // Reajusta el render tras cambiar de tamano (el area cambio mucho)
      if (this.pdfDoc) {
        this.$nextTick(() => this.onScroll());
      }
    },
    // F11: entra/sale de pantalla completa (Esc sale solo, es nativo)
    onKeydown(e) {
      if (e.key === "F11") {
        e.preventDefault();
        this.toggleFullscreen();
      }
    },
    goToPage(n) {
      if (!this.numPages) return;
      n = Math.min(Math.max(n, 1), this.numPages);
      const host = this.$refs.canvasHost;
      const c = host && host.querySelector(`.wv-page-wrap[data-page="${n}"]`);
      if (c) c.scrollIntoView({ behavior: "smooth", block: "start" });
      this.currentPage = n;
    },
    prevPage() {
      this.goToPage(this.currentPage - 1);
    },
    nextPage() {
      this.goToPage(this.currentPage + 1);
    },
    // Actualiza el indicador de pagina segun el scroll
    onScroll() {
      const host = this.$refs.pages;
      const wrap = this.$refs.canvasHost;
      if (!host || !wrap) return;
      const hostTop = host.getBoundingClientRect().top;
      const pages = wrap.querySelectorAll(".wv-page-wrap");
      let cur = this.currentPage;
      pages.forEach((c) => {
        if (c.getBoundingClientRect().top - hostTop <= 120) {
          cur = Number(c.dataset.page);
        }
      });
      this.currentPage = cur || 1;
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
      this.teardownObserver();
      this.loading = false;
      this.errorMsg = "";
      this.numPages = 0;
      this.currentPage = 1;
      this.rotation = 0;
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
  mounted() {
    this._onFsChange = this.onFullscreenChange.bind(this);
    this._onKeydown = this.onKeydown.bind(this);
    document.addEventListener("fullscreenchange", this._onFsChange);
    document.addEventListener("webkitfullscreenchange", this._onFsChange);
    document.addEventListener("keydown", this._onKeydown);
  },
  beforeUnmount() {
    if (this._onFsChange) {
      document.removeEventListener("fullscreenchange", this._onFsChange);
      document.removeEventListener("webkitfullscreenchange", this._onFsChange);
    }
    if (this._onKeydown) {
      document.removeEventListener("keydown", this._onKeydown);
    }
    this.disposeViewer();
  },
};
</script>

<style scoped>
#WebViewer {
  border: 1px solid #b0bec5;
  border-radius: 6px;
  overflow: hidden;
  margin-bottom: 8px;
  /* Tope relativo a la ventana: solo actua en pantallas bajas,
     asi el visor no se pega al footer; en monitores grandes no cambia nada */
  max-height: calc(100vh - 110px);
}
/* Pantalla completa: ocupa todo (anula el ancho/alto fijo que pasa la pantalla) */
#WebViewer.wv-fullscreen {
  width: 100vw !important;
  height: 100vh !important;
  max-width: none !important;
  max-height: none !important;
  margin: 0 !important;
  border: 0;
  border-radius: 0;
}
.wv-toolbar {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 7px 12px;
  background: #ffffff;
  border-bottom: 1px solid #e0e0e0;
  flex: 0 0 auto;
}
.wv-zoom {
  min-width: 52px;
  text-align: center;
  font-size: 15px;
  color: #444;
  cursor: pointer;
  user-select: none;
}
.wv-pagecount {
  font-size: 15px;
  color: #666;
  padding: 0 8px;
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
  /* "safe center": centra las paginas que caben, pero las mas anchas que el
     contenedor las alinea a la izquierda para que su borde izq no se recorte
     y se pueda hacer scroll horizontal hasta verlo todo. */
  align-items: safe center;
  gap: 12px;
  padding: 16px;
}
.wv-canvas-host >>> .wv-page-wrap {
  background: #fff;
  border: 1px solid #bdbdbd;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
  flex: 0 0 auto;
}
.wv-canvas-host >>> .wv-page {
  display: block;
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

<!-- Global (sin scoped): el q-tooltip se renderiza en el body via portal -->
<style>
.wv-tt {
  background: #37474f;
  color: #ffffff;
  font-size: 12px;
  padding: 4px 8px;
  border-radius: 4px;
}
</style>
