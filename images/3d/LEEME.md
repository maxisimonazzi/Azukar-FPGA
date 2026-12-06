# Azukar FPGA — modelo para web

Modelo de presentación generado a partir de [la placa de KiCad](../../project/azukar-fpga.kicad_pcb), revisión 2.0 de la rama `pcb-rev2.0` en `b5df868`. Se retiró Z1 y se mantuvieron los cuatro conectores laterales. R4 figura como opcional en el esquema y se muestra montada, como en el ensamblaje por defecto de KiCad. El dorso muestra la serigrafía actualizada para LED 0–7 y BTN0_–BTN7_.

## Qué archivo usar

- [azukar-web.glb](azukar-web.glb) — 2.231.512 bytes (2,23 MB). Incluye texturas y usa KHR_mesh_quantization y EXT_texture_webp.
- [azukar-web-meshopt.glb](azukar-web-meshopt.glb) — 1.324.508 bytes (1,32 MB). Misma geometría y materiales, comprimidos con Meshopt. Requiere EXT_meshopt_compression. El decodificador clásico y su licencia están en [vendor/](vendor/).
- [azukar-poster.webp](azukar-poster.webp) — 93.964 bytes (94 KB). Versión liviana y transparente del render hero.
- [Frente WebP](azukar-front.webp) y [dorso WebP](azukar-back.webp) — 121 KB y 105 KB.
- [Hero PNG](azukar-hero.png), [frente PNG](azukar-front.png) y [dorso PNG](azukar-back.png) — renders transparentes de mayor calidad. Las copias de `images/` se usan en el README.
- [azukar-editable.blend](azukar-editable.blend) — escena de Blender 5.0.1 con las seis texturas empaquetadas, cámara e iluminación. Abre en Previsualización de material.

Las dimensiones del PCB se mantienen en 100 × 75 × 1,6 mm. glTF utiliza metros. La cara de componentes apunta hacia +Y en el GLB. La escena Blender conserva la cara de componentes hacia +Z.

## Qué se optimizó

Los dos GLB tienen 63.216 triángulos y 18 primitivas. Las primitivas son lotes de geometría y material. Sombras y otras pasadas pueden sumar llamadas de dibujo en el visor.

- Las 200 vías pequeñas se representan mediante textura/relieve superficial, sin cilindros ni perforaciones internas.
- Se conservan las 85 perforaciones de las huellas; se simplifica su contorno.
- Pistas, máscara, pads, logos y serigrafía se obtienen de las capas reales del PCB, no de una imagen inventada.
- Se simplifican los componentes y se agrupa la geometría por material.
- Se añaden materiales de plástico, cerámica y metal. El color, la rugosidad y el relieve son una aproximación visual basada en las referencias; no una medición física.
- El color de cada cara se guarda a 2048 × 1536; los mapas de relieve y propiedades del material, a 1024 × 768. Se comprimen en WebP.

No es un modelo para fabricación, análisis mecánico preciso o inspección de vías internas. No se inventaron marcas láser ni textos de los chips ausentes en los modelos fuente. La apariencia final también depende de la iluminación y exposición del visor.

## Cómo evitar que frene la página

La compresión del archivo por sí sola no elimina el coste de cargar el motor 3D, preparar materiales y subir datos a la GPU.

1. Mostrar azukar-poster.webp como imagen normal al abrir la página.
2. Cargar el código del visor y asignar el GLB solamente al pulsar «Explorar en 3D».
3. Mantener la imagen mientras se prepara el modelo; conservarla también si WebGL o la carga fallan.
4. No precargar el GLB ni importar el motor 3D desde el módulo inicial.
5. Evitar el giro automático permanente. En visores propios, renderizar cuando cambia la vista; limitar la resolución en pantallas de alta densidad.

El botón de activación protege la carga inicial. Al activar el 3D todavía puede haber trabajo en el hilo principal: no es una garantía de cero pausas en todos los dispositivos. La descarga asíncrona, un setTimeout o requestIdleCallback por sí solos no llevan todo el render a un worker.

Para model-viewer 4.3.1, cargar la biblioteca con import() dentro del manejador del botón y crear el elemento después. Si se usa la variante Meshopt, antes de crear el elemento:

```js
customElements.get('model-viewer').meshoptDecoderLocation =
  '/ruta-a-los-assets/vendor/meshopt_decoder.js';
```

Esa propiedad requiere el script clásico incluido, no meshopt_decoder.module.js. Para un visor Three.js propio, configurar GLTFLoader.setMeshoptDecoder() con el módulo MeshoptDecoder correspondiente. Con azukar-web.glb no hace falta esta configuración.

Referencias oficiales: [carga en model-viewer](https://modelviewer.dev/examples/loading/), [API de model-viewer](https://modelviewer.dev/docs/index.html), [gltfpack](https://github.com/zeux/meshoptimizer/blob/v1.2/gltf/README.md).

## Verificación y alcance

Se revisaron los renders de frente, dorso y perspectiva. Se reabrió el Blender para comprobar las seis texturas empaquetadas y el modo de previsualización. El validador glTF no encontró errores ni advertencias en los dos GLB. El validador no inspecciona internamente los datos comprimidos de Meshopt.

La landing de Azukar Toolbox usa el WebP de perspectiva como imagen inicial y monta el GLB Meshopt al pulsar «Explorar en 3D».

Se usaron KiCad 10.0, Blender 5.0.1 y gltfpack 1.2. La [atribución del diseño y de los modelos](ATTRIBUTION.txt) acompaña al editable y a los GLB.

