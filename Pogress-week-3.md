## Week 3

In week 2 heb ik ervoor gezorgd dat de meeste functies werkte zodat ik kon beginnen met het maken van modules,
dit heb ik gedaan aan de hand van een module map te maken, deze heb ik uiteindelijk wel veranderd maar was erg 
behulpzaam voor het begin. 

![Module map](https://github.com/Fabienne02/Quotes/blob/main/assets/Module%20map.png)

Toen heb ik samen met een klas genootje mijn code compleet omgezet, Mijn  XMLHttpRequest veranderd naar Fetch URL.
En heb terwijl ik mijn code herschreef in modules een router API mee genomen voor de hashroutes.

```export function handleRoutes() {```
    ```routie(```
      ```{```
      ```'': () => {```
        ```displayLoading()```
        ```getData()```
        ```.then(response => {```
          ```renderGetData(response)```
          ```hideLoading()```
        ```}).catch(error => showError(error))```
        ```},```
        ```'random': () => {```
          ```displayLoading()```
          ```getData()```
          ```.then(response => {```
            ```renderRandomQuote(response)```
            ```renderGetData(response)```
            ```hideLoading()```
          ```})```
        ```}```


    ```}) ```
```}```

Hierbij bestaat mijn JS uit de volgende modules:
- app.js = een verwijzing naar de router.js
- Router.js = regelement van functies per hash route
- Renderdata.js = De functies waarbij de api tot visuele vorm komt
- Getdata.js = Fetch van API 
- states.js = Error en loading state