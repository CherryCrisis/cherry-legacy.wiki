Rendu voulu:
---
Jeu de puzzle scénaristique à la première personne utilisant des mécaniques "non-euclidiennes" (portails et scènes imbriquées) inspiré de jeux comme Portal et The Talos Principle.

<img src="uploads/337d89e581c844af305ccea25bf74c2d/talos_principle.jpeg" alt="talos"  width="400"/>  <img src="uploads/6bb17a25be8093ebc20eaa2271f50c35/portal-corner.jpg" alt="talos" width="400"/>

Tasks souhaitées:
---
* Rendering:
  - Non-euclidean
     - Portails, stencil et cell system (50h)
  - Portails avec effets post-process différents (3h)
  - Pipelines flexibles (2h)
  - PBR (10h)
  - Lit (1h)
  - ToonShading (30min)
  - Shadows (1h)
  - Particles system (25h)
  - Camera
     - FPP avec differentes perspectives (30min)
  - Animations
     - Skeletal mesh (5h)
     - Vertex animation (3h?)
* Scripting:
  - Shader Scripting (35h)
  - Mono/SWIG
     - Scripting des components (50h)
     - Scripting de resources (10h)
     - Scripting des pipelines de rendu (10h)
* Maths:
  - PhysX avec collisions basiques (50h)
* Inputs Manager:
  - Events, Keycodes et named inputs (5h)
* Editor:
  - Content browser (5h)
  - Scene editing (10h)
     - Edition des materiaux (3h)
* Architecture
  - Scene cell system (15h)
  - Skybox par cell (1h)
  - Component system simple (3h)
  - Multithreading (25h)
  - Serialization (10h)

Ordre de priorité:
---
* Maths                    ✔️
* PCH                      ✔️
* Rendering system         ⏱️
* Editor viewport          ✔️
* LIT                      ✔️
* Resource Manager         ✔️
* Input Manager            ✔️
* Scripting                ✔️
* Components System        ✔️
* Debug                    ✔️
* Serialization            ✔️
* Hot reload               ✔️
* Implémentation Editor/Game ✔️
* PhysX                    ⏱️
* Event system             ✔️
* Multithreading           ✔️
* Non-euclidean            ⏱️
* Post process             ⏱️
* Content browser          ✔️
* PBR                      ✔️ 
* Animation                ❌
* Shader scripting         ❌
* Sound manager            ❌
* Particle system          ❌
* UI                       ❌
* User accessibility       ⏱️
* HUB                      ⏱️
* Profiling                ⏱️