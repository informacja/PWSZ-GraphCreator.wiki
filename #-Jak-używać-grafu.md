1. Edytować graf można za pomocą **pola wprowadzania**  po lewej stronie.
2. Format wprowadzania to :

	- wierzchołek początkowy
	- wierzchołek końcowy 	
	- waga ścieżki
	> W jednej linii może być opisana tylko jedno połączenie
	
	> Po wprowadzeniu wartości , wszystkie dane zostaną sprawdzone a ilość poprawnych połączeń 
	zostanie wypisana nad polem wprowadzania
	
	> W przypadku błędnego wprowadzenia algorytm pominie linie oraz wypisze ilość niepoprawnych linii nad polem wprowadzania

4. Wciskając spację można **zamroźić** graf.
5. Algorytm oblicza **najlepszą drogę** , pod polem wprowadzania wypisze punkty przez które przechodzi oraz koszt pokonania tej drogi. Na grafie jest ona zaznaczona kolorem zielonym.

# O grafie
Dane wprowadzania są w formacie TSV ( Tab-Separated Values ) i są one odrazu parsowane.
Za parsowanie jak i za algorytm grafu odpowiada stworzony przez firme Microsoft TypeScript który jest nadzbiorem JavyScript.
Za dynamiczną wizualizację grafu odpowiedzialna jest biblioteka 3Djs.
