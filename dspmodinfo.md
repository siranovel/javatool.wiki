dspmodinfo
==========
  javaクラスのModule情報を表示するプログラム

* 表示項目  
  - Module名
  - Version
  - requires
  - exports
  - opens
  - uses
  - providers

* 使い方  
  $ dspmodinfo フルクラス名


* 出力サンプル  

<pre>
$ dspmodinfo jdk.nio.zipfs.ZipCoder
Module name:jdk.zipfs
version:11.0.3
requires:
        java.base
exports:
opens:
uses:
providers:
        java.nio.file.spi.FileSystemProvider
</pre>

* クラス図  
![dspmodinfo](https://github.com/siranovel/javatool/blob/master/images/pkgDspModInfo.jpg)

* シーケンス図
![dspmodinfo](https://github.com/siranovel/javatool/blob/master/images/sdDspModInfo.jpg)
