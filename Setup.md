Install mongodb, i.e. `apt-get install mongodb`, or however it's done on your OS.  We don't need the system-wide service, so we can stop it:

    sudo service mongodb stop
    sudo update-rc.d -f mongodb remove

Then:

    git clone https://github.com/iozag/breeze-kendo.git
    cd breeze-kendo
    npm install
    mkdir db
    mongod --dbpath db

Open a new console.  To init the database:

    git clone https://github.com/mishoo/northwind-mongo.git
    cd northwind-mongo
    sh mongo-import.sh

To run the test page, `node bin/server.js` in the breeze-kendo2 dir, and open http://localhost:3000/

"Save changes" is broken in this demo, seems due to a bug in breeze-mongodb (watch the server console on "save").  The "save" server-side handler appears to expect the request to provide a metadata argument, but Breeze.js doesn't send it.  Any case, that's not a bug of our wrappers, I suspect with a better server side (Breeze seems to best support ASP.NET) it should work flawless.