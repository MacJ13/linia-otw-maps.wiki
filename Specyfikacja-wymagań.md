Wymagania funkcjo# nalne:

1. strona jest responsywna I adaptuje się do rozmiarów ekranu telefonu komorkowego.
2. mapa pozwala na sterowanie przezreoczystoscia warst
3. mapa ma hierarchiczny layer kontroler TODO: ustalić jakie wastwy I ich hierarchie
4. mapa pozwala na podglądanie atrybutów dla features z bazy danych
5. strona podzielona jest na następujące warswy tematyczne:
> historie wojenne
> archeologia kolejowa
> Architektura I zabytki
> Obiekty sakralne
> swider
> geoquest
> wszystkie razem
6. mapa wyświetla warstwy rastrowe z geoservera. Do war‎stw rastrowych należą: stare mapy, fotografie lotnicze, ortofotomapy UAV, inne warswy wms (np west galicien)
7. przy klikaniu na warstwy słychać dzwieki interaktywne, np przewracanie strony
8. slychac‎ muzykę ambientowa, które można włączać I wylaczac
9. słychać geotagowane dźwięki ambientowe w zależności od lokalizacji (można włączać I wylaczac)
10. słychać dziwqieki ambientowe ogóle (np. wiatr, szelest liscie, zwierzęta itd). Można wylaczac I wyłączać. (domyślnie wylaczone)
11. mapa ma warstwę efektów meteorologicznych jak wiatr, desz‎cz
12. aplikacja pokazuje aktualny stan pogody poprzez API (opcjonalne)
13. wymag ogóle: interaktywne, immersyje itd...
14. strona ma link do patronite
15. strona ma link do sklepu (zdjęcia UAV)
16. strona przedtawia chmury punktów zabytkow
17. ‎mapa umożliwia włączenie wastwu DTM, zarówno z geoportal, jak I UAV dla wybranych obszarow
18. każdy feature jest opisany atrybutami jak np, nazwa, typ, rok, opis, współrzędne (TODO: ustalić strukturę bazy danych)
19. Wszystkie kontrolery znajdują się w jednym toolbarze nad mapa
20. layer controler znajduje się po za mapa
21. mapa umożliwia wydruk do pdf
22. każdy symbol dla features jest w miarę możliwości unikatowy
23. strona posiada nad navbarem nagłówek że zmieniającym zdjęciami z drona. Zdjęcia mogą być też dynamiczne (gif). Zdjęcia te będą też sprzedawane w sklepie
24. strona posiada navbar na którym widoczne są następujące zakładki: home, mapa, about, kontakt, sklep.
25. ‎strona bardzo mocno skupia się na tematycze związanej ze swidrem
26. mapa ma narzędzia zwiazne z pomiarem odległości I powierzchni
27. mapa pozwala użytkownikowi dodawać features
28. strona ma panel administracyjny,
29. strona umożliwia zakładanie konta I logowanie do sewisu z różnymi uprawnieniami
30. strona posiada forum do zakładania wątków I dzielenia się wiedza
31. w trybie mobilnym widoczna jest lokalizacja użytkownika 
32. ‎w rogu mapy wyświetla się logo przedsięwzięcia 
33. w rogu mapy widoczna jest skala w metrach
34. mapy obsługują polski system 2180 (TODO: przeanalizować czy jest sens)
35. budynki przedtawiane są jako warswy poligonowe z punktowym symbolem
36. etykiety elementów podluznych, npn, torow, rzek, ulic, renderuja się dynamicznie (notiledWMS)
37. Warstwy wektorowe są udostpniane jako WFS (?)
38. ‎Strona jest robiona na podstawie projektu GUI wzorowanej na innej aplikacji webowej.

# Wymagania pozafunkcjonalne:

Server: Linux

MVC

Stack:
React
Leaflet
Geoserver
Postgresql
Geodjango
Cesium3D
Wymagania biznesowe


Strona jest promowana na social media a zdjęcia z drona na instagram
Model biznesowy BPMN lub bussines activity diagram
‎sklep posiada osobna stronę internetową. Główna postać to galeria, gdzie możliwość kupinia wydrukowanych na papierze fotograficznym I obramowanych zdjęć z drona ze swiadra I okolic, stylizowane mapy do powieszenia na ścianie, I inne pierdoly. Przykład w necie: Baltyk.co