**MacPorts**
The following ports are available from [MacPorts](http://www.macports.org):
* [qore](http://trac.macports.org/browser/trunk/dports/lang/qore/Portfile)
* [qore-devel](http://trac.macports.org/browser/trunk/dports/lang/qore-devel/Portfile)
* [qore-freetds-module](http://trac.macports.org/browser/trunk/dports/lang/qore-freetds-module/Portfile)
* [qore-json-module](http://trac.macports.org/browser/trunk/dports/lang/qore-json-module/Portfile)
* [qore-mysql-module](http://trac.macports.org/browser/trunk/dports/lang/qore-mysql-module/Portfile)
* [qore-openldap-module](http://trac.macports.org/browser/trunk/dports/lang/qore-openldap-module/Portfile)
* [qore-oracle-module](http://trac.macports.org/browser/trunk/dports/lang/qore-oracle-module/Portfile)
* [qore-pgsql-module](http://trac.macports.org/browser/trunk/dports/lang/qore-pgsql-module/Portfile)
* [qore-ssh2-module](http://trac.macports.org/browser/trunk/dports/lang/qore-ssh2-module/Portfile)
* [qore-uuid-module](http://trac.macports.org/browser/trunk/dports/lang/qore-uuis-module/Portfile)
* [qore-xml-module](http://trac.macports.org/browser/trunk/dports/lang/qore-xml-module/Portfile)
* [qore-yaml-module](http://trac.macports.org/browser/trunk/dports/lang/qore-yaml-module/Portfile)

The following older ports (still functional, but not getting much attention at the moment) are also available from [MacPorts](http://www.macports.org):
* [qore-asn1-module](http://trac.macports.org/browser/trunk/dports/lang/qore-asn1-module/Portfile)
* [qore-glut-module](http://trac.macports.org/browser/trunk/dports/lang/qore-glut-module/Portfile)
* [qore-ncurses-module](http://trac.macports.org/browser/trunk/dports/lang/qore-ncurses-module/Portfile)
* [qore-opengl-module](http://trac.macports.org/browser/trunk/dports/lang/qore-opengl-module/Portfile)
* [qore-xmlsec-module](http://trac.macports.org/browser/trunk/dports/lang/qore-xmlsec-module/Portfile)

To install MacPorts on your Mac, look [here](http://www.macports.org/install.php).

Once MacPorts has been installed, you'll need to update your port list to get the Qore port with:
```bash
prompt% sudo port selfupdate
```

Then, just type the following command to download, compile, and install qore:
```bash
prompt% sudo port install qore
```

For example, to install a module:
```bash
prompt% sudo port install qore-pgsql-module
```

MacPorts will install dependent ports automatically (for qore: `zlib`, `pcre`, `openssl`, `bzip2`, etc).
