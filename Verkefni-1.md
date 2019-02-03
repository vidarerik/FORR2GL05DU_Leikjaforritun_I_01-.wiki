# FORR2GL05DU_Leikjaforritun_I_01- Verkefni_1

#### 1.Útskýrðu e. GameLoop í leikjagerð og í Unity. (1%)
Gameloop gerir kleift fyrir skilvirkni flutning og nákvæma tímasetningu, óháð hraða tækisins, flutning og kóða á sama ramma.
Það virkar eins og while,for eða önnur loop í önnur forrit mál nema þau eru unnin sérstaklega til að vinna með römmum ,Það mætti segja loops on steroids.
Það þarf ekki að hafa áhyggjur á að skrifa og fínstilla kjarna lykkju leiksins.

Hérna eru nokkur dæmi hvernig GameLoop virka í Unity:

#### LateUpdate: 
LateUpdate er kallað einu sinni á ramma, eftir að Update er lokið. Allir útreikningar sem eru gerðar í Update verða lokið þegar LateUpdate hefst. Algeng notkun fyrir LateUpdate væri eftirfarandi þriðji maður(e. Third-person) myndavél. Ef þú lætur persónu þína færa sig og síðan inn í Update getur þú framkvæmt allar hreyfingar í LateUpdate. Þetta  tryggir að persónan hafi hreyft sig áður en myndavélin fylgir stöðu sinni.
```unity
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour
{
    void LateUpdate()
    {
        transform.Translate(0, Time.deltaTime, 0);
    }
}
```

#### Update: 
Update() er kallað einu sinni á ramma. Það er aðal fyrir rammauppfærslur.

Update() er kallað á hverjum ramma, óháð tíma liðnum frá síðustu ramma
Gott fyrir hreyfingu, InputControl o.fl. (mest af þeim tíma sem þú notar Update)

Venjulega er notað Time.DeltaTime til að taka mið af tíma (td fyrir GameObject Hreyfingar)

```unity
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour
 void Update()
    {
        update += Time.deltaTime;
        if (update > 1.0f)
        {
            update = 0.0f;
            Debug.Log("Update");
        }
    }

```
#### FixedUpdate:
FixedUpdate er kölluð oftar en Update. Hægt er að kalla á það mörgum sinnum á ramma, allir útreikningar og uppfærslur á eðlisfræði eiga sér stað strax eftir FixedUpdate. Þegar þú notar hreyfiaðgerðir innan FixedUpdate þarftu ekki að margfalda gildin þínar með Time.deltaTime. Þetta er vegna þess að FixedUpdate er kallað á traustann tímamælir, óháð rammanum.

```unity
using UnityEngine;
using System.Collections;

public class UpdateAndFixedUpdate : MonoBehaviour
{
    void FixedUpdate ()
    {
        Debug.Log("FixedUpdate time :" + Time.deltaTime);
    }
    
    
    void Update ()
    {
        Debug.Log("Update time :" + Time.deltaTime);
    }
}
```
#### 2. Hvað er leikjavél? Berðu saman tvær leikjavélar, t.d. Unity og Unreal (1%)

Leikjavél er umhverfi sem er hannað af mörgu fólki til þess að auðvelda búa til 3D/2D leiki eða sýndarveruleika fyrir menntun eða annað slíkt. Það hefur margt að bjóða eins og graphics,physics engine,collision detection,sound,scripting,animation,AI,networking,streaming,mm,threading etcetera.. svo það þurfi ekki að "reinventa the wheel".

Aðrir gera sitt einstakt engine eða modda önnur engine fyrir sínar eigin þarfir eitt gott dæmi er RE Engine.
RE Engine er leikjavél þróuð af Capcom. Upphaflega byggð fyrir Resident Evil 7, það hefur síðan birst í Devil May Cry 5 og Resident Evil 2 endurgerð. RE Engine inniheldur ýmsar nýjar grafísku og flutningsaðferðir eins og Subsurface Scatters (skyggniaðferð sem notuð er til að framleiða mjög raunhæf húð), photorealistic render og raunveruleg skygging. Characterar, föt og hlutir eru skönnuð með því að nota 3D myndir.

Bera sama unity og unreal engine:

* Unity notar skriftu tungumál eins og UnityScript og C# meðan Unreal notar C++, og skriftu eins og Lu
* Unreal inniheldur Blueprints en í Unity þarftu að fá eign eins og PlayMaker til að gera hluti án kóða.
* Unreal veitir fullan kóða án endurgjalds. Unity gefur nokkrar open source en leikjavél þarf greitt leyfi (ekki ódýrt).
* Unreal er ókeypis fyrirfram og vill aðeins 5% af ársfjórðungslegum tekjum ef það fer yfir $3000. Unity gefur ókeypis leyfi en ef þú vilt taka meira alvara þarf að borga.
* Hingað til er Unreal stöðugra á hugbúnaðarplötum(playstation,xbox etc) en Unity, Unity er auðveldara að þróa fyrir farsíma.
* Unity er þægilegt að læra og það er auðvelt að kafa rétt inn. Unreal er svolítið brött námslína.
* Unity buildar hraðar en Unreal Engine.

#### 3.Útskýrðu hvernig árekstur (e. collision detection) gæti verið útfærður í leik meðsýnidæmi (kóði, skýringamynd, stærðfræði osfrv.). (1%)

Collision detection er aðferð fyrir tölvuna til þess að greina hvort að tveir eða fleirri hlutir hafa snert hvort annað eða klesst.
 It's an important part of many games. It's there in Pacman, in Pong, and it's in Quake 3. Collision detection can be used for physics, for restricting movement, for determining whether a weapon or bad guy affects a player, etc. Collision detection methods vary depending on what's required, but there are some general principles that are useful for many types of games.

Í grundvallaratriðum collision detection er kerfi til að ákvarða hvort tveir hlutir rekast á hvort annað(e. collide).

Í leikjum þínum verður þú oft að finna árekstra milli hluta. Þetta getur tengst NPC eða hlutum sem þú munt safna eða hafa samskipti við. Í þessu skyni er hægt að nota colliders. Það eru nokkrar tegundir af colliders sem notuð eru (til dæmis isTrigger) og hluturinn sem þú vilt uppgötva áreksturinn (t.d. spilar ákveðið audio þegar snert er invisible collider).

Math:
Example:
We have two circles, with centers (x1,y1), (x2,y2) and radii r1, r2. The radii remain constant, but the first circle moves (2, 7) in one second, and the other moves (-1, 2) in one second. The question is, will they collide in that second?
From this we have:
P1(t) = (x1 + 2t, y1 + 7t)
P2(t) = (x2 - t, y2 + 2t)
Further,
R(t) = [(x1 + 2t) - (x2 - 2t)]2 + [(y1 + 2t) - (y2 + t)]2 = (x1 - x2 + 3t)2 + (y1 - y2 + 5t)2 = 
(x1 - x2)2 + (y1 - y2)2 + 3t(2x1 - 2x2 + 3t) + 5t(2y1 - 2y2 + 5t) = 
[32+52]t2 + 2[3(x1 - x2) + 5(y1 - y2)]t + [(x1 - x2)2 + (y1 - y2)2]

This is a quadratic equation in t. We don't even have to solve it for t, because the original question was whether the two circles will collide. So we find the minimum of the function R(t). To do that, we take the derivative of R(t). We get:

R'(t) = 2[32+52]t + 2[3(x1 - x2) + 5(y1 - y2)]

And we solve for t1 when R'(t1) = 0 :

t1 = -[3(x1 - x2) + 5(y1 - y2)] / [32+52]
We're almost done. First, we see if the distance between the circle centers (squared) at the time t gotten above is less than the sum of the radii (squared). In other words, we check: R(t1) < (r1 + r2)2 ?

If the distance between the centers smaller than the sum of the radii at that t, this means the circles collide at that t. Finally, we have to check whether 0 < t < 1. If the question asked, "will the circles ever collide if they continue moving this way forever?" we would be done. But the question asked whether the circles would "collide in that second." Checking whether t is between 0 and 1 is easy. So, if we've gotten this far, then the circles will collide.

Actually, if we analyze the method we used to get the answer, we can get a general solution to the problem of two moving circles. If circle 1 moves (a1, b1) units per second, and circle 2 moves (a2, a2) units per second, then the minimum distance time will be:

(1) t1 = -[(a1 - a2)(x1 - x2) + (b1 - b2)(y1 - y2)] / [(a1 - a2)2 + (b1 - b2)2]

In our example, a1 - a2 = 3 and b1 - b2 = 5.
In fact, we see that we don't need to know the movements of the circles in absolute coordinates. We only need to know the movement of the balls relative to each other. If we take the center of circle 1 to be the origin, then the equation for t1 can be something like:

(2) t1 = -[ax + by] / [a2 + b2]

Compare this to equation (1).

Code:
<script type="application/processing">
float circleCenterX;
float circleCenterY;
float circleRadius;

void setup() {
  size(300, 300);
  circleCenterX = width/2;
  circleCenterY = height/2;
  circleRadius = 100;
}

void draw() {
  background(0);
  //Collision
  if(dist(mouseX, mouseY, circleCenterX, circleCenterY) < circleRadius){
    fill(255, 0, 0);    
  }

   fill(0, 255, 0); 
  }
  
  ellipse(circleCenterX, circleCenterY, circleRadius*2, circleRadius*2);
}
</script>
<canvas> </canvas>

#### Unity Code Collision:
```unity
// called when the cube hits the floor
    void OnCollisionEnter2D(Collision2D col)
    {
        Debug.Log("OnCollisionEnter2D");
    }
```
 ![](https://koenig-media.raywenderlich.com/uploads/2012/06/7_forces_ratio.jpg)

#### 4. Hvað er e. asset? Nefndu algengar tegundir (0.5%) 

	Asset eru hlutir,scriptur,ljós og fl sem eru hægt að sækja á netinu það sem aðrir hafa 
        búið til fyrir okkur eða þú sjálfur í því leikja umhverfi sem er notað, 
        þau geta annað hvort verið verslað með peningum eða fengið frítt.

#### 5. Hvað er e. game object og hvernig tengist það e. components í e. Inspector? (1%) 

      Útskýring á bakvið game objecta eru hlutir sem að eru settir 
      inní umhverfinu þeir geta verið allt til eins og 
      ljós,camera,special effectar, primitive objectar(Kúlur,Kassar etc.)
      Componentar eru settir í gameobjecta til þess að bæta við hegðun(functionality) sem eru scriptur
      ,colliderar sem skynjar umhverfið með physics eða hljóð til þess að spila þegar eitthver triggerar(snertir) 
      colliderinn með því að haka við is trigger á collider og miklu meira...!

#### 6. Hvað er líkt og ólíkt með game object og prefab? (0.5%) 
       Það er hægt að hugsa um prefab eins og klasa eða blueprint af objecti sem er hægt að draga í unity umhverfinu svo 
       það sé hægt að nota marga af sama hlutinum. Svo er það svo þægilegt ef það er modify einn hlut erfa (inherita) 
       hinir hlutirnir þann hlut sem var breyttur.

#### 7. Hvert er samband þríhyrnings og e. mesh í 3D umhverfi? (0.5%) 
     Það er notað þrihyrninga vegna þess tölvan renderar hluti á skjáinn þannig með að nota aðferð sem kallast Triangle 
     Rasterization. Allir þrívíddarhlutir það sem við sjáum á skjáinn eru búnir til af pinku litlum rúmfræðilegum hlutum 
     sem eru kallaðir frumstæður. Þríhyrningar,Quadrilateral, n-gons etc. Eru dæmi um frumstæður. Það er einblínt á 
     þríhyrninga, ástæðan fyrir því er að allir hlutir geta verið skiptir í þríhynringa en þríhyrningar geta ekki verið 
     skiptir í annað en þríhyrninga. Útaf þessu, að teikna þríhyrninga er mun auðveldara heldur en að teikna polygona.
     Það er ástæðan fyrir því að þríhyrningar eru svo mikið notaðir í tölvu graffík.

#### 8. Hvað er tags og layers? (0.5%) 
     Tags er notað til þess að aðrir hlutir geta fundið aðra hluti eða interacta við þá.
     Það er líka mjög hentugt að nota tags til þess að triggera collidera þeir finna út hvort að player sé að klessa á 
     t.d. enemy,hlut eða safngrip(collectables), tags eru mikið notaðir í scripting.
     Layers geta verið notaðir til þess að einangra hluti eins og að setja hlut á layer og láta cameruna ekki sjá þann 
     layer þannig geturu stjórnað því auðveldlega. Svo er það líka hentugt til að stjórna ljós á ákveðnum hlutum.

#### 9. Útskýrðu stuttlega hlutverk eftirfarandi glugga/svæði í Unity: (1%) 
#### a) Scene view

       Í þessum glugga er hægt að draga hluti í frá project tab,
       Hérna sérðu sjónrænt hvar hlutir eru staðsettir í umhverfinu.
       Það er notað músina til þess að færa,stækka,minnka hluti og zooma inn og út.
       Einnig er það til að ferðast(e.navigate) með því að halda niður hægri músa takkann og nota „wasd“ takkana á 
       lyklaborðinu eins og að stýra fljúgandi player.

#### b) Game view 
      Game view glugginn er notaður til að sjá hvernig leikurinn spilar eða í öðrum play testa leikinn.
      Þegar það er ýtt á play takkann sem er staðsettur sirka í miðjunni verður skjárinn aðeins grárri á
      litinn sem á að láta vita að það það sé í play mode sem þýðir að þú ert að prufa leikinn og allar breytingar sem eru 
      gerðar verða ekki vistaðar þegar hætt er í play mode.

#### c) Project 
      Project svæði inniheldur skjöl sem eiga innihalda öll game object þau eru meðal annars: 
      **Documents,Examples,Images,Prefabs,Scenes,Scripts** og fl ef óskað er eftir.

#### d) Hierarchy
     Heirarchy tab inniheldur gameobject sem eru þegar í umhverfinu þeir eru raðaðir í stigveldum eða foreldra tré.  
     Gameobject sem er inní annað gameobjecti er talið sem krakki hans sem þýðir að ef það er breytt hann 
     eitthvað(Transform,rotate,scale) hefur það áhrif á krakkann(og barnabarn o.s.frv) líka.

#### e) Inspector
     Inspector tab sérðu upplýsingar um þann hlut sem er valdur(e. highlighted) það er hægt að sjá hvað hann heitir, hvar 
     hann er staðsetur, hvernig hann er snúinn og hvað hann er stór . Einnig eru fleirri components sem er hægt að bæta 
     við eins og rigidbody,scriptur,renderar og mikið meira.
![Grín](http://johnstejskal.com/wp/wp-content/uploads/2015/05/StuckInFloor_feature.png)