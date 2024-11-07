Welcome to the academy-boutique-hotel-technikum-2024-gruppec wiki!

### Repo clonen ###
`git clone https://...`

### Starten der Umgebung ###
`npm run dev` = das Vue Projekt im Browser starten

### aktuelle Version holen ###

- `git fetch origin`
- `git merge origin/zB use case1` 

### Neuen Zweig erstellen ###

- `git checkout <ausgangsbranch>`
- `git checkout -b <neuer-branch-name>`

### Änderungen das erste Mal commiten ###
`git push --set-upstream origin feature-branch`
Feature-branch = teritärer Branch", also derived from auf dem ich arbeite!

### Änderungen commiten ###
1) `git add .`
2) `git commit -m "Kommentar der Änderungen"` Tipp: keine Sonderzeichen verwenden wie % & $ 
3) `git push origin name_des_aktuellen_übergeordneten_branches`


### Merge Feature in Usecase Branch

1. `git checkout usecase1`
2. `git pull origin usecase1` prüfen ob usecase1 aktuell ist
3. `git merge ricarda-lp`
4. `git commit -m "Merge ricarda-lp branch into usecase1"`
5. `git push origin usecase1`

## Benennung Branches

component/name zb: pagination/marina oder change-colors/tamara

auf Englisch

* Main = primärer branch
* UsecaseXY = sekundärer Branch
* Feature/name = tertiärer Branch

### Commits

auf Deutsch ;-)

Wir commiten/pushen einzelne Komponenten und nicht alle files. Jemand muss einen eigenen Branch generieren, um die Komponenten einzubinden. 

