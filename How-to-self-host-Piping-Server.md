Piping Server is designed for self-hosting easily for security and privacy purposes. It can be deployed on Linux, macOS and Windows.

## way1: Docker

Run on <http://localhost:8181>

```bash
docker run -p 8181:8080 nwtgck/piping-server
```

### Docker with restart=always

Run on <http://localhost:8181>

```bash
docker run -p 8181:80 -d --restart=always nwtgck/piping-server --http-port=80
```

## way2: Glitch

Remix with <https://glitch.com/~piping>


## way3: Runkit

Clone this notebook with <https://runkit.com/nwtgck/piping>

## way4: Repl.it

Fork with <https://repl.it/@nwtgck/piping>

## way5: Heroku

Deploy to Heroku: <https://elements.heroku.com/buttons/nwtgck/piping-server>

## way6: single binary

```bash
curl -L https://github.com/nwtgck/piping-server-pkg/releases/download/v1.7.0-2/piping-server-pkg-linuxstatic-x64.tar.gz | tar xzvf -
./piping-server-pkg-linuxstatic-x64/piping-server --http-port=8888
```

see <https://github.com/nwtgck/piping-server-pkg> to find ways to deploy on macOS and Windows.


## way7: npm

```bash
# Install
npm install -g piping-server
# Run a server
piping-server --http-port=8181
```

## way8: npx

```bash
npx piping-server --http-port=8181
```

## way9: Rust
Binaries are found in the release.  
<https://github.com/nwtgck/piping-server-rust>

## way10: Go
<https://github.com/nwtgck/go-piping-server>
