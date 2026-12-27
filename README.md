# Why does my metal look black in Three.js?

[Try the live example](https://macouinea-web.github.io/threejs-black-metal-fix/) · [Download the 512 px HDR](https://github.com/macouinea-web/threejs-black-metal-fix/raw/refs/heads/main/02-Graphite-512.hdr)

![The same machined dial without lighting and with Graphite](./before-after.webp)

Switch **Before** and **After**, then drag the rotation slider. The camera and metal stay fixed. Only the environment changes. This isolates one cause of black metal in a glTF viewer without changing the authored material.

## Reproduce it in your project

Save the HDR beside the page served by your development server. Run this in an ES module with three and three/addons/ mapped to r183, after creating the scene, camera and renderer.

~~~js
import * as THREE from 'three'
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js'

const hdr = await new HDRLoader().loadAsync('./02-Graphite-512.hdr')
hdr.mapping = THREE.EquirectangularReflectionMapping
scene.environment = hdr
scene.environmentRotation.y = -65 * Math.PI / 180
renderer.render(scene, camera)
~~~

If the rim rotates but the background stays still, that is expected. The example lights the metal without changing the backdrop.

| Symptom | Next check |
| --- | --- |
| Request fails or the loader rejects the file | Check the Network response. A development server can return HTML even with status 200. Check filename case and relative path. |
| Only one part ignores rotation | Check for an explicit material.envMap. That map takes priority. Rotate material.envMapRotation.y if you intend to keep it. |
| The highlight looks broad | Compare roughness and the roughness texture before changing exposure. A rough surface spreads the reflection. |
| The comparison stays static | Check WebGL 2 support. The fallback keeps a still comparison, the HDR and the code available. |

See the Three.js documentation for [Scene](https://threejs.org/docs/pages/Scene.html) and [MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html).

## Offline use and rights

Download this repository with Code → Download ZIP, extract it and open index.html in desktop Chrome. Everything required to render the dial is embedded. The demo does not upload or open your own models.

Adapt the example snippet freely in your projects. See [lighting usage](USE.txt) and the [Three.js MIT notice](THREE-LICENSE.txt). The dial, synthetic lighting and example were developed with AI assistance.

## Optional lighting files

The direct HDR above is enough to follow the entire example. We also publish [Graphite in two resolutions with an offline viewer (free, optional contribution)](https://gum.co/u/fketoaen) and [five additional looks plus Graphite (USD 12)](https://gum.co/u/wchcvh7x). These are our own tracked Gumroad links.
