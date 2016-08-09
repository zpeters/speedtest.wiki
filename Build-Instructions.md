# Prerequisites
## Installing Go
First install Go

https://golang.org/doc/install

# Building speedtest
- Clone speedtest <code>go get github.com/zpeters/speedtest</code>
- Install speedtest (also installs dependencies) 
-- <code>cd ~/go/src/github.com/zpeters/speedtest</code>
-- <code>go install</code>

# Cross Compiling
- <code>cd ~/go/src/github.com/zpeters/speedtest</code>
- <code>GOOS="linux" GOARC="arm" go build -o speedtest-linux-arm</code> (see http://dave.cheney.net/2015/08/22/cross-compilation-with-go-1-5)