# Prerequisites
## Installing Go
First install Go

https://golang.org/doc/install


# Building speedtest
- Clone/build speedtest <code>go get github.com/zpeters/speedtest</code>
- <code>cd ~/go/bin/code>
- <code>./speedtest</code>

# Cross Compiling
- <code>cd ~/go/src/github.com/zpeters/speedtest</code>
- <code>GOOS="linux" GOARCH="arm" go build -o speedtest-linux-arm</code> (see http://dave.cheney.net/2015/08/22/cross-compilation-with-go-1-5)

# Install Glide (optional)
For just building speedtest the "go get" command below is all you need.  Glide will allow you to override the "latest" packages and build against the "supported" package versions in glide.yaml and glide.lock.  See https://github.com/Masterminds/glide

- <code>go get github.com/Masterminds/glide</code>
- See glide documentation for creating and using the "vendor" folder