Piping Server is designed for self-hosting easily for security and privacy purposes. It can be deployed on Linux, macOS and Windows. This introduces serveral ways to host your own Piping Server.

## way 1: Docker

Run on <http://localhost:8181>

```bash
docker run -p 8181:8080 nwtgck/piping-server
```

### Docker with restart=always

Run on <http://localhost:8181>

```bash
docker run -p 8181:80 -d --restart=always nwtgck/piping-server --http-port=80
```

### HTTPS with Let's Encrypt

Run HTTP on `http://your_domain:8080/` and HTTPS on `https://your_domain:8443/`

```
docker run -v /etc/letsencrypt:/etc/letsencrypt:ro -p 8080:8080 -p 8443:8443 nwtgck/piping-server --http-port=8080 --enable-https --https-port=8443 --key-path=/etc/letsencrypt/live/your_domain/privkey.pem --crt-path=/etc/letsencrypt/live/your_domain/fullchain.pem
```


## way 2: single binary

```bash
curl -L https://github.com/nwtgck/piping-server-pkg/releases/download/v1.12.1/piping-server-pkg-linuxstatic-x64.tar.gz | tar xzvf -
./piping-server-pkg-linuxstatic-x64/piping-server --http-port=8181
```

### HTTPS with Let's Encrypt
Run HTTP on `http://your_domain:8080/` and HTTPS on `https://your_domain:8443/`

```bash
curl -L https://github.com/nwtgck/piping-server-pkg/releases/download/v1.12.1/piping-server-pkg-linuxstatic-x64.tar.gz | tar xzvf -
sudo ./piping-server-pkg-linuxstatic-x64/piping-server --http-port=8080 --enable-https --https-port=8443 --key-path=/etc/letsencrypt/live/your_domain/privkey.pem --crt-path=/etc/letsencrypt/live/your_domain/fullchain.pem
```

see <https://github.com/nwtgck/piping-server-pkg> to find ways to deploy on macOS and Windows.

## way 3: Repl.it

Fork with <https://repl.it/@nwtgck/piping>  
<img width="340" alt="image" src="https://user-images.githubusercontent.com/10933561/167054343-70266124-6e7d-4d0f-bdf9-ee5422ef86d0.png">


## way 4: Heroku

Deploy to Heroku: <https://elements.heroku.com/buttons/nwtgck/piping-server>  
<img width="256" alt="image" src="https://user-images.githubusercontent.com/10933561/167054453-3d147265-ecf0-404c-91db-351225395dca.png">


## way 5: Glitch

Remix with <https://glitch.com/~piping>  
<img width="284" alt="image" src="https://user-images.githubusercontent.com/10933561/167054396-571cd982-b7a3-4dc3-b247-bde86827fdad.png">


## way 6: Runkit

Clone this notebook with <https://runkit.com/nwtgck/piping>  
<img width="280" alt="image" src="https://user-images.githubusercontent.com/10933561/167054569-ac3eade7-cc7b-4e18-8197-b7cea8d81dbd.png">


## way 7: npm

```bash
# Install
npm install -g piping-server
# Run a server
piping-server --http-port=8181
```

## way 8: npx

```bash
npx piping-server --http-port=8181
```

## way 9: Rust
Binaries are found in the release.  
<https://github.com/nwtgck/piping-server-rust>

## way 10: Go
<https://github.com/nwtgck/go-piping-server>
