Make sure Mocha, Instanbul, and NYC are installed.  
`npm install -g mocha`  
`npm install -g istanbul`  
`npm install -g nyc`  

Use `npm test` to run the tests.
Alternatively use `nyc --reporter=html npm test` to generate code coverage files,  
then navigate to `./coverage` and open `index.html`.