Methode van Odijk et al.

![image](https://github.com/ObjectVision/BegrenzingBebouwdGebied/assets/48675272/aba569ea-b00f-42ab-a062-53b227d5dc1f)

Uitwerking van bovenstaand figuur:
- **stap 0: voorbereidingsfase**
  - primair/secundair/buitengebied/infra op basis van BBG en classificering
- **stap 1: ingesloten secundair bebouwd gebied**
  - secundair ingesloten door primair
   - buffer primair met 16m
   - Intersect secundair 16m buffer met buitengebied. De resulterende smalle stroken worden gecombineerd met de primair buffer. Want als secundair door infra is afgesloten van buitengebied telt dat ook mee als insluiting.
   - buffer secundair klein, dan dyna_point, dan kijk of alle punten in de primair combi buffer liggen, dan is ingesloten en wordt het bebouwd.
   - Secundair dat is grenst aan groot (> 15ha) buitengebied buiten primair gebied, wordt ook als omsloten gezien. **_Dit is een vage regel, verder uitzoeken._**
  - secundair niet ingesloten = de rest
- **stap 2: rol van de verhardingsgraad**
  - Niet ingesloten secundair gebied, verharding > 30%, dan bebouwd gebied.
  - Niet ingesloten secundair gebied, verhadring < 30%, dan niet bebouwd gebied. 
- **stap 3: definitie ondergrens bebouwd gebied en clustering bebouwd gebied**
  - Cluster bebouwd gebied, > 5 ha dan blijft het bebouwdgebied
  - Cluster bebouwd gebied, < 5 ha dan wordt het niet bebouwd gebied
- **stap 4: afsnijding infrastructuur**
  - infra zonder bebouwd gebied aan weerzijden, dan niet bebouwd gebied
  - infra aan weerszijde bebouwd gebied, dan wordt het bebouwd gebied.
- **stap 5: ingesloten buitengebied**
  - niet bebouwd gebied omsloten door bebouwd gebied en < 25 ha, dan bebouwd gebied
  - niet bebouwd gebied omsloten door bebouwd gebied en > 25 ha, dan blijft het niet bebouwd.
  - niet omsloten, dan blijft het niet bebouwd.




