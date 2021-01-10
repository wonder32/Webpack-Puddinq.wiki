```
 assets  
└─── src  
|   └─── js  
|   │   main.js  
|   │   footer.js  
|   |   └─── modules  
|   |   |   main.js  
|   |   |   footer.js  
|   └─── img  
|   └─── scss  
|   |   style.scss  
|   |   footer.scss  
```
All files in the src folder will be monitored for changes (except files in img) if you are running 'npm run dev'

The only required file is main.js (or whatever you call it in the entry field of webpack.config.js)

You can delete al files and build your own, but these are here to display the underlining connections