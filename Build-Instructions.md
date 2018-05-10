# Prerequisites
## Installing Go
First install Go

https://golang.org/doc/install

# Building speedtest
- Clone/build speedtest <code>go get github.com/zpeters/speedtest/cmd/speedtest</code> 
  - _This might look a little odd, but it is correct.  The "main" program is not in the root, it is in the "cmd" folder._
- <code>cd $GOPATH/bin/</code>
- <code>./speedtest</code>

# Cross Compiling
- <code>cd $GOPATH/src/github.com/zpeters/speedtest</code>
- <code>GOOS="linux" GOARCH="arm" go build -o speedtest-linux-arm</code> (see http://dave.cheney.net/2015/08/22/cross-compilation-with-go-1-5)
  - see <code>$GOPATH/src/github.com/zpeters/speedtest/scripts/cross-compile.sh</code> for a more extensive example