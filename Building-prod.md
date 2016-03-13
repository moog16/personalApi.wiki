## building FE
```
cd /home
cd /reactPersonalPage
git pull
jspm i; npm i;
gulp buildProd
```

## building BE
```
cd ../personalApi
git pull
npm i
```


## restarting server
```
ps aux | grep node
kill < PID >

OR 

forever stopall
forever start --spinSleepTime=10000 index.js 
```
