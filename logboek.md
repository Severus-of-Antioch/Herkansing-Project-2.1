# logboek

datum: 26/11


## omschrijving

Ik ben nu bezig met data verzamelen. Ik verzamel de data van de oscilloscoop met 200mV en 1 sec time base als instellingen op single trigger. en ik gebruik de vernier go direct gas pressure sensor om de druk verschil te meten. de huidige druk waarde is 101.9 kPa en temperatuur is 20.3 celsius. setup ziet er zo uit:
![image](IMG_9021.JPG)

## data volgorde

ik doe nu eerst de volledige seringe druk in het volume.

vervolgens doe ik de helft van de seringe.

beide metingen 5 keer


## ter herinnering

![image](test.png)

wat we hier zien is het begin waar de trigger te zien is, vervolgens niks, en wanneer de sinus begint (rond 400 hier) dan begin ik met seringe indrukken, het eindigd rond 850 hier, waar ik het dan loslaat waardoor de grafiek opeens raar word.

datafiles 1 t/m 5 zijn volledige seringe en 6 t/m 10 zijn halve seringe.

Ik zie net ook dat bij de csv's van vernier alles word opgeslagen in steeds nieuwe kolommen, pak steeds de laatste tween kolommen voor de correcte tijd en druk meting.

zoals in de foto te zien is is de seringe iets meer dat 20mL wanneer ik hem volledig indruk maar ik zal het voor de tweede dataset steeds bij 14mL (te zien op de foto eronder) indrukken. 

![image](IMG_9022.JPG)

![image](image.png)

## druk data

er zijn meer kolommen dan dat we gebruiken, degene die we gebruiken zijn:
1. dataset 1
2. dataset 4
3. dataset 5
4. dataset 7
5. dataset 8
6. dataset 9
7. dataset 10
8. dataset 11
9. dataset 12
10. dataset 13

## eigenschappen

zoals gezegd temp is 20.3 celsius, gas chamber volume is 9.975 cm, en laser golflengte hadden we op 530nm gemeten (groen).

## theoretische onderbouwing

Assumptie: Lorentz–Lorenz equation, constante temperatuur: 

$$\frac{n^2-1}{n^2+2}=\frac{4\pi}{3}\frac{\mathcal{N}}{V}\alpha_m$$ en $$PV=Nk_BT$$
$$PV=\mathcal{N}k_BT$$
$$\frac{n^2-1}{n^2+2}=\frac{4\pi\alpha_m}{3k_BT}P$$

$$n^2-1\approx 2(n-1)$$

$$n-1\approx\frac{2\pi\alpha_m}{k_B T}P$$

Omschrijven geeft:

$$n-1\approx\frac{2\pi\alpha_m}{k_BT}P \to n-1\propto P$$

Experiment geeft: initiele situatie $n_1-1=kP_1$ en eindsituatie $n_2-1=kP_2$ samen geeft het $n_2-n_1=k(P_2-P_1)$.

We weten nu $k=\frac{N\lambda}{2L(P_2-P_1)}$

Samen met hiervoor:

$$n_1-1=\frac{N\lambda P_1}{2L(P_2-P_1)}$$