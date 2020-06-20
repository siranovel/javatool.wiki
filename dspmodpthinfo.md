dspmodpthinfo
=============
  module path 情報を表示するプログラム
  
* 表示項目
  - isOpen
  - isAutomatic
  - Version
  - requires
  - exports
  - opens
  - uses
  - providers
  - packages

* 使い方  
  $ dspmodpthinfo modulePath

* 出力サンプル  

<pre>
./dspmodpthinfo ./lib
isOpen:false
isAutomatic:true
version:42.2.9
--- requires ---
java.base Modifier: MANDATED
--- exports ---
--- opens ---
--- uses ---
--- provides ---
java.sql.Driver
--- packages ---
org.postgresql.replication.fluent
org.postgresql.shaded.com.ongres.scram.common
org.postgresql.translation
org.postgresql.shaded.com.ongres.scram.common.bouncycastle.pbkdf2
org.postgresql.replication.fluent.logical
org.postgresql.replication
org.postgresql.core
org.postgresql.jdbc3
org.postgresql.jdbc2
org.postgresql.util
org.postgresql.geometric
org.postgresql.ds
org.postgresql.shaded.com.ongres.scram.common.stringprep
org.postgresql.jre7.sasl
org.postgresql.shaded.com.ongres.scram.common.gssapi
org.postgresql.gss
org.postgresql.shaded.com.ongres.scram.common.exception
org.postgresql.jdbc
org.postgresql.replication.fluent.physical
org.postgresql.hostchooser
org.postgresql.xa
org.postgresql.sspi
org.postgresql
org.postgresql.shaded.com.ongres.stringprep
org.postgresql.shaded.com.ongres.saslprep
org.postgresql.copy
org.postgresql.ssl
org.postgresql.jdbc2.optional
org.postgresql.shaded.com.ongres.scram.client
org.postgresql.shaded.com.ongres.scram.common.util
org.postgresql.core.v3.replication
org.postgresql.core.v3
org.postgresql.ds.common
org.postgresql.largeobject
org.postgresql.shaded.com.ongres.scram.common.message
org.postgresql.shaded.com.ongres.scram.common.bouncycastle.base64
org.postgresql.osgi
org.postgresql.fastpath
org.postgresql.ssl.jdbc4


</pre>
* クラス図  
![dspmodpthinfo](https://github.com/siranovel/javatool/blob/master/images/pkgDdspModPthInfo.jpg)

* シーケンス図
![dspmodpthinfo](https://github.com/siranovel/javatool/blob/master/images/sdDdspModPthInfo.jpg)
