When you use [delphy.bio](https://delphy.bio/), your data is never uploaded to the web server. The delphy code is downloaded to your browser, and the file you upload stays in your local browser. All the same, there may be times when you want to run delphy locally. This is simple, but you'll need [python](https://www.python.org/downloads/) or another web server installed. 

All the files you will need are readily available from the [releases page](https://github.com/fathominfo/delphy-web/releases/), which lists all the public releases of `delphy-web`. You probably want the most recent features, and that will in the first release at the top of the page. For each release there's a section called "Assets", and in there you will find a zip file named something like `delphy-<version number>-standalone.zip`. For example, the yellow arrow below points to where you would find it at the time of this writing: 
<img width="1190" height="936" alt="Screen grab of the delphy releases page, with a yellow arrow pointing to a downloadable file. This zip file contains the files required to deploy delphy on your own server." src="https://github.com/user-attachments/assets/2aaf47ed-1f28-4792-b0c4-99d8115319cc"/>

Download this file and unzip it. In the resulting folder, you'll see all the documents you need to run delphy. If you have python installed on your computer, delphy is a mere double-click away: on Windows, open `server.py`, and on Mac, open `server.tool`. This will start a simple development python web server and open the Delphy page in a browser. 

If you are deploying delphy on a publec web server, this folder is structured to be the document root for delphy (you should delete the `server.py` and `server.tool` files in this case). Additionally, the web server needs to be configured with a few headers. You will need:
```
Cross-Origin-Opener-Policy     same-origin
Cross-Origin-Embedder-Policy   require-corp
```
These are necessary for running the multi-threaded web assembly code. Without it, when you run delphy, you will get an error like: 
```
Could not initialize delphy. Please check your network connection and try again. 
If you continue to have trouble, please let us know at delphy@fathom.info.
```
