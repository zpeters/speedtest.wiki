# Prerequisites
## Installing Go
First install Go

https://golang.org/doc/install

## Install Glide
Then install glide for dependency management

https://github.com/Masterminds/glide

- <code>go get github.com/Masterminds/glide</code>
- <code>cd ~/go/src/github.com/Masterminds/glide</code>
- <code>go install</code>

# Building speedtest
- Clone speedtest <code>go get github.com/zpeters/speedtest</code>
- <code>cd ~/go/src/github.com/zpeters/speedtest</code>
- Get our dependencies <code>glide install</code>
- <code>go build</code>
- <code>go install</code>

# Cross Compiling
- <code>cd ~/go/src/github.com/zpeters/speedtest</code>
- <code>GOOS="linux" GOARC="arm" go build -o speedtest-linux-arm</code> (see http://dave.cheney.net/2015/08/22/cross-compilation-with-go-1-5)