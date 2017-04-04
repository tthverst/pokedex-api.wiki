Install Mocha, Instanbul, and NYC.  
`npm install -g mocha`  
`npm install -g istanbul`  
`npm install -g nyc`  

Use `npm test` to run the tests.
And use `nyc --reporter=html npm test` to generate code coverage files.  
Then navigate to `./coverage` and open `index.html`.