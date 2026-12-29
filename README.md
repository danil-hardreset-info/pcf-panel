# PCF Panel

Panel tematów Promo Content Factory w przeglądarce: https://danil-hardreset-info.github.io/pcf-panel/

Strona jest jawna (bez hasła) i wyłączona z wyszukiwarek. To repo zawiera tylko workflow, który buduje stronę z prywatnych repo i publikuje ją na GitHub Pages: po każdym pushu na `main` w repo systemu i w repo danych (workflow `panel-refresh.yml` robi pusty commit na gałęzi `refresh` tego repo, a `refresh.yml` uruchamia budowę) i zapasowo z crona co 15 minut (GitHub odpala go rzadziej). Kod panelu jest w prywatnym repo systemu (`ui/`).
