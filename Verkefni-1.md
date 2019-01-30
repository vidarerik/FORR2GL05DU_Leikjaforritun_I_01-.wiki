Welcome to the FORR2GL05DU_Leikjaforritun_I_01- wiki!
#### 1.Útskýrðu e. GameLoop í leikjagerð og í Unity. (1%)

Game loop allows for efficient rendering and accurate timing regardless of the speed of the device, rendering and code on the same frame,
Use the platform’s event loop:

It’s simple. You don’t have to worry about writing and optimizing the core loop of the game.

It plays nice with the platform. You don’t have to worry about explicitly giving the host time to process its own events, caching events, or otherwise managing the impedance mismatch between the platform’s input model and yours.

You lose control over timing. The platform will call your code as it sees fit. If that’s not as frequently or as smoothly as you’d like, too bad. Worse, most application event loops weren’t designed with games in mind and usually are slow and choppy.

#### 2. Hvað er leikjavél? Berðu saman tvær leikjavélar, t.d. Unity og Unreal (1%)
Software-dev env to build videogames, the core functionality includes renderer for 2D or 3D graphics,physics engine or collision detection,sound,scripting,animation,AI,networking,streaming,mm,threading etcetera..
Compare unity vs godot:
Godot:
-It is open-source (truly free with no fees or royalties owed), the engine's source code is fully editable and accessible, which also allows you to add what ever changes to the engine you want, including adding ANY new Library, DLL or API.
-If C# or unity script look intimidating, GD script might help you since it’s closer to Python.
Unity:
-It doesn't handle 2D and 3D as well as Unity does. Also it doesn't seem to have the same capabilities of mixing 2D and 3D elements in the same 'scene'.
-Godot is a lot harder to set up and to use than Unity. Games made with Godot in 2018 commonly seem very basic and low quality, suggesting that although good-looking games can be made with Godot, it is hard to set it all up. Unity does a lot of that work for you. For example, Unity automatically imports PNG's, FBX's, OBJ's, MP3's, etc. Godot uses plug-ins to add basic features like that, similar to the way Blender3D works. So you'd have to add a PNG plug-in to import PNG's for example.

#### 3.Útskýrðu hvernig árekstur (e. collision detection) gæti verið útfærður í leik meðsýnidæmi (kóði, skýringamynd, stærðfræði osfrv.). (1%)
Collision detection is the computational problem of detecting the intersection of two or more objects.
 It's an important part of many games. It's there in Pacman, in Pong, and it's in Quake 3. Collision detection can be used for physics, for restricting movement, for determining whether a weapon or bad guy affects a player, etc. Collision detection methods vary depending on what's required, but there are some general principles that are useful for many types of games.
Basically collision detection is a system of determining whether two objects collide. If there are more than two objects, then you can consider pairs of objects individually. What constitutes an "object" varies with implementations.
The position functions can be anything you want. If an object is moving in a straight line, then you have a linear equation. If you have acceleration, such as gravity, then you might have a quadratic or cubic equation, etc.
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
Unity Code Collision:
// called when the cube hits the floor
    void OnCollisionEnter2D(Collision2D col)
    {
        Debug.Log("OnCollisionEnter2D");
    }
 

#### 4. Hvað er e. asset? Nefndu algengar tegundir (0.5%) 

	Asset eru hlutir,scriptur,ljós og fl sem eru hægt að sækja á netinu það sem aðrir hafa 
        búið til fyrir okkur eða þú sjálfur sem nota unity, 
        þau geta annað hvort verið verslað með peningum eða frítt.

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
     þríhyrninga ástæðan fyrir því er að allir hlutir geta verið skiptir í þríhynringa en þríhyrningar geta ekki verið 
     skiptir í annað en þríhyrninga.Útaf þessu, að teikna þríhyrninga er mun auðveldara heldur en að teikna polygona.
     Það er ástæðan fyrir því að þríhyrningar eru svo mikið notaðir í tölvu graffík.
#### 8. Hvað er tags og layers? (0.5%) 
	Tags er notað til þess að aðrir hlutir geta fundið aðra hluti eða interacta við þá.
     Það er líka mjög hentugt að nota tags til þess að triggera collidera þeir finna út hvort að player sé að klessa á 
     t.d. enemy,hlut eða safngrip(collectables),
     Layers geta verið notaðir til þess að einangra hluti eins og að setja hlut á layer og láta cameruna ekki sjá þann 
     layer geturu stjórnað því auðveldlega. Svo er það líka hentugt til að stjórna ljós á ákveðnum hlutum.
#### 9. Útskýrðu stuttlega hlutverk eftirfarandi glugga/svæði í Unity: (1%) 
#### a) Scene view
	Í þessum glugga er hægt að draga hluti í frá project tab,
	Hérna sérðu visually hvar hlutir eru staðsettir í umhverfinu
	Nota músina til þess að færa,stækka,minnka hluti og zooma inn og út.
       Einnig er það til að ferðast(e.navigate) með því að hlada niður hægri músa takkann og nota „wasd“ takkana á 
       lyklaborðinu eins og að stýra fljúgandi player.
#### b) Game view 
	Game view glugginn er notaður til að sjá hvernig leikurinn spilar eða í öðrum testa leikinn.
	Þegar það er ýtt á play takkann sem er staðsettur sirka í miðjunni verður skjárinn aðeins grárri á
      Litinn sem á að láta vita að það það sé í play mode sem þýðir að þú ert að prufa leikinn og allar breytingar sem eru 
      gerðar verða ekki vistaðar þegar hætt er í play mode.
#### c) Project 
      Project tab inniheldur skjöl sem eiga innihalda öll game object þau eru meðal annars: 
      Documents,Examples,Images,Prefabs,Scenes,Scripts og fl ef óskað er eftir.
#### d) Hierarchy
     Heirarchy tab inniheldur gameobject sem eru þegar í umhverfinu þeir eru raðaðir í listum eða foreldra tré. Gameobject 
     sem er inní annað gameobjecti er talið sem krakki hans sem þýðir að ef það er breytt hann 
     eitthvað(Transform,rotate,scale) hefur það áhrif á krakkann líka.
#### e) Inspector
     Inspector tab sérðu upplýsingar um þann hlut sem er valdur(highlighted) það er hægt að sjá hvað hann heitir, hvar 
     hann er staðsetur, hvernig hann er snúinn og hvað hann er stór . Einnig eru fleirri components sem er hægt að bæta 
     við eins og rigidbody,scriptur,renderar og fl.
