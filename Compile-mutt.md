apt-get install build-essential libgpgme11-dev libgnutls-dev libsasl2-dev libtokyocabinet-dev libkrb5-dev libncursesw5-dev xsltproc lynks elinks docbook-xsl
  * make sure to install libncursesw5-dev, not libncurses5-dev - libncurses5-dev does not support unicode

Other needed software: postfix, mailutils

MUTTDIR=mutt ./configure --prefix=$HOME/$MUTTDIR --sysconfdir=$HOME/$MUTTDIR/etc --mandir=$HOME/$MUTTDIR/man --with-docdir=$HOME/$MUTTDIR/doc --with-mailpath=/var/mail --disable-dependency-tracking --enable-compressed --enable-debug --enable-fcntl --enable-hcache --enable-gpgme --enable-imap --enable-smtp --enable-pop --with-curses --with-gnutls --with-gss --with-idn --with-mixmaster --with-sasl --without-gdbm --without-bdb --without-qdbm --build x86_64-linux-gnu build_alias=x86_64-linux-gnu

make
sudo make install