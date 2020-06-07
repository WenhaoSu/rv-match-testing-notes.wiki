# Notes on project build status

Here is the meaning of status icons:
* :heavy_check_mark: : Build success, and can run all test cases while revealing potential undefined behaviors.
* :large_orange_diamond: : Build success, can run most test cases but will fail in some.
* :red_circle: : Build success, but failed to run all test cases.
* :black_circle: : Build failure.
* :large_blue_diamond: : Have dig deep into the code and found some interesting results.


| Project | Link | Notes | Status |
| ----------- | ----------- | ----------- | ----------- |
| scrypt | https://github.com/Tarsnap/scrypt | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/scrypt/README.md) | :black_circle: |
| bogosort | https://github.com/samirahmed/bogosort |  |
| bogosort_small | https://github.com/runtimeverification/rv-match_testing/tree/master/tests/bogosort | Build successfully..no errors..but taking around 400-500 times the time taken by gcc | :heavy_check_mark: |
| spin | http://spinroot.com/spin/Src/spin647.tar.gz | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/spin/README.md) | :heavy_check_mark: |
| tcpdump | https://github.com/the-tcpdump-group/tcpdump | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/tcpdump/README.md) | :red_circle: :large_blue_diamond: |
| vim | https://github.com/vim/vim | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/vim/README.md) | :black_circle: |
| libpcap | https://github.com/the-tcpdump-group/libpcap.git | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/libpcap/README.md) | :large_orange_diamond: |
| getty | https://github.com/StarchLinux/getty | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/getty/README.md) | :black_circle: :large_blue_diamond: |
| mawk | https://invisible-island.net/mawk/mawk.html | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/mawk/README.md) | :red_circle: :large_blue_diamond: |
| wget | https://github.com/mirror/wget | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/wget/README.md) | :black_circle: |
| libuv | https://github.com/libuv/libuv | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/libuv/README.md) | :red_circle: |
| dpkg |  https://salsa.debian.org/dpkg-team/dpkg | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/dpkg/README.md) | :black_circle: |
| remotery | https://github.com/Celtoys/Remotery | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/remotery/README.md) | :black_circle: :large_blue_diamond: |
| coreutils | https://github.com/coreutils/coreutils | [Testing results](https://github.com/WenhaoSu/rv-match-testing-notes/blob/master/tests/coreutils/README.md) | :black_circle: :large_blue_diamond: |