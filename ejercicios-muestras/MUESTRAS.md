# Muestras de bibliotecas de técnica en 3D

Revisión del 1 de diciembre de 2026. **Este ZIP no trae ningún archivo de muestra**: la licencia de las cuatro bibliotecas prohíbe redistribuir su material en un repositorio público. A continuación están los enlaces directos para verlas o descargarlas en su web.

| Producto | Tipo | Precio | Licencia | ¿Se puede redistribuir? |
|---|---|---|---|---|
| [MoveKit](https://movekit.com) | Clips MP4 en bucle renderizados en 3D | Pago único: 3,99 € por clip; Starter (157 ejercicios) 109 €, Home (352) 149 €, Gym (429) 179 €, Complete (588) 219 €. El precio cambia según el país | MoveKit License Agreement v1.1: licencia comercial perpetua sin atribución; marca blanca = 1 licencia por marca | No: prohíbe «redistribute… or make the raw Content files available» y publicar enlaces a los archivos |
| [RepDB](https://repdb.co) | Animaciones 2D con aspecto de arcilla mate (no son 3D) y fotos fijas | Pago único: Stills 299 $, Standard 499 $ (con animaciones), Custom desde 999 $; versión femenina +59 $ o +99 $ | Licencia comercial; atribución opcional en los planes de pago. Plan gratuito (solo fotos fijas, en GitHub y Hugging Face) con atribución obligatoria y uso solo dentro de la app | No: las animaciones de muestra son solo para evaluar (LICENSE-DATA, término 6), y el plan gratuito prohíbe republicar el conjunto de datos |
| [Your Move Exercise API (YMove)](https://ymove.app/exercise-api) | Vídeo HD grabado (no es 3D) | Suscripción mensual: Starter 19 € (con marca de agua), Pro 29 €, Scale 79 €, Growth 149 €, Enterprise 349 €; el pago anual regala 3 meses | API con clave `X-API-Key` y licencia por marca. 25 clips gratuitos para uso comercial citando «Exercise video by Your Move» con enlace | No: prohíbe «redistribute the videos» y redistribuir los clips gratuitos como biblioteca |
| [CGTrader · Muscle Anatomy Rigged Animated 43 Exercise Highlights](https://www.cgtrader.com/3d-models/character/human-anatomy/muscle-anatomy-rigged-animated-43-exercise-highlights) (vendedor Oussema3D) | Modelo 3D con esqueleto, 43 animaciones y 20 mapas de resaltado (BLEND/FBX/GLB/OBJ/STL) | 49 $ pago único, o con la suscripción de CGTrader (34,99 $/mes por 25 modelos) | CGTrader Royalty Free License | No: solo se puede usar integrado en un producto propio (término 21A.2). Las imágenes de la ficha no tienen licencia |

## Enlaces directos a las muestras públicas (comprobados con curl)

**MoveKit**
- ZIP de muestra gratuito (Pull Ups y Dumbbell Chest Fly): https://movekit.com/downloads/movekit-free-sample.zip
- Press de banca (vista previa MP4): https://nhfzzqhmoyed3wnl.public.blob.vercel-storage.com/exercises/barbell-bench-press/neutral-v1-final/neutral-v1-7feb9da4c8be5281/video-preview-BNybWVT2jJ68NKgMajX55yFA4O3fga.mp4
- Sentadilla (MP4 con marca de agua): https://nhfzzqhmoyed3wnl.public.blob.vercel-storage.com/exercises/barbell-squat/watermark-full-frame-20261101/video-watermarked-ReV7yGW2jw18QPogW925lQk4KKmr6v.mp4
- Dominadas (vista previa MP4): https://nhfzzqhmoyed3wnl.public.blob.vercel-storage.com/exercises/pull-ups/fixes-20261112/c52a44dc4cd9909291d4cb66c57e27e6eae911a86dc825ace47b6609d4a4b331/video-preview-fSkeYspPhTp1kCUATm6JjZzHmuD3B0.mp4

**RepDB**
- Dominada (WebP animado): https://repdb.co/preview/images/animations/pull-up.webp
- Fotos fijas: https://repdb.co/preview/images/classic/pull-up-start.webp y https://repdb.co/preview/images/classic/front-squat-start.webp
- ZIP de vista previa (261 MB): https://cdn.repdb.co/repdb-assets/site/repdb-preview.zip
- Lista de ejercicios: https://repdb.co/exercise-list.json
- Plan gratuito (fotos fijas): https://huggingface.co/datasets/RepDB/exercise-dataset

**YMove**
- Kettlebell swing (MP4): https://ymove.app/api/free/13263f92-5fe2-4d92-bec0-808f8b315620
- Elevación lateral con mancuerna (MP4): https://ymove.app/api/free/a16f0235-20eb-4306-b9cc-c01ae51b3b9b
- Los 25 clips gratuitos: https://ymove.app/free-exercise-videos
- Especificación OpenAPI (el único endpoint que no pide clave): https://exercise-api.ymove.app/api/v2/openapi.json

**CGTrader**
- Imágenes de la ficha: https://img-new.cgtrader.com/items/7829371/3426ee1249/muscle-anatomy-rigged-animated-43-exercise-highlights-3d-model-3426ee1249.webp y https://img-new.cgtrader.com/items/7829371/0331b78403/muscle-anatomy-rigged-animated-43-exercise-highlights-3d-model-0331b78403.webp

## Cosas que conviene confirmar
- RepDB se contradice: su web describe el paquete de vista previa como «CC BY-NC», pero su LICENSE-DATA dice que es solo para evaluar. Aquí se ha tomado como no redistribuible. Aunque fuera CC BY-NC, tampoco se podría usar en una app comercial.
- CGTrader bloquea la descarga automática de la ficha, así que el precio (49 $) se ha leído a través de un proxy. En los resultados de búsqueda aparecían otros precios (14,70 $, 24,50 $), quizá de ofertas.
- Las cuatro bibliotecas dan el precio en la moneda que muestra su web (EUR o USD); el de MoveKit varía según el país.
