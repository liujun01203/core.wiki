XML File 
-----------
-----------

Content
-----------

```
...
require
  owncloud
      version
  application
      id
      version
  php 
      version
      module ( via extension_loaded or function exists)
      setting + value
  database
      type
      version
  executable
      name
      version
  operating_system
      type
      version
...
```

Version
-----------

version should be
- Exact ( 1.0.0)
- Wildcard (1.0.*)
- List of comma separted version (1.0.0,1.0.1)
- Range => operator + combination (>=1.0,<1.1)


Format
-----------

First proposal (eMerzh):

```
<info>
<id>myapp</id>
<name>My App</name>
<require>
  <owncloud>&gt;4,&lt;4.5.1</owncloud>
  <application><id>req1</id></application>
  <application><id>req2</id><version>5.*</version></application>
  <php-module><id>ldap</id></phpmodule>
</require>
</info>
```

Second proposal (arkascha):
```
<info>
<id>myapp</id>
<name>My App</name>
  <require>
    <owncloud min="4" max="4.5" />
    <application id="otherapp" min="0.2" />
    <php type="core" min="5.4" />
    <php type="module" name="ldap" />
    <php type="setting" name="post_max_size" min="3M" />
    <database name="sqlite" min="3" />
    <executable name="gpg" min="2.0" check="gpg --version" pattern="^gpg \(GnuPG\) (2.0.19)" />
  </require>
</info>
```

Third proposal (arkascha):
The idea is to make a single test for each tag. For each tag the atributes define which test routine to use (from a catalog), so the "how". Against what is to be tested, so the "what" is always the content of the tag, so a version number, a name and so on. 
```
<info>
<id>myapp</id>
<name>My App</name>
  <require>
    <owncloud version="min">4</owncloud>
    <owncloud version="max">4.5</owncloud>
    <application id="otherapp" version="min">0.2</application>
    <php type="core" version="min">5.4</php>
    <php type="module" check="name">ldap</php>
    <php type="module" check="function">json_encode</php>
    <php type="setting" name="post_max_size" version="min">3M</php>
    <database name="sqlite" version="min">3</database>
    <executable name="gpg" version="min" check="gpg --version" pattern="^gpg \(GnuPG\) (2.0.19)">2.0.2</executable>
  </require>
</info>
```
And another All of them mixed proposition? (eMerzh)

```
<info>
<id>myapp</id>
<name>My App</name>
  <require>
    <owncloud minversion="4" maxversion="4.5" />
    <owncloud version="max">4.5</owncloud>
    <application minversion="0.2">otherapp</application>
    <php type="core" minversion="5.4" />
    <php type="module">ldap</php>
    <php type="function">json_encode</php>
    <php type="setting" name="post_max_size">3M</php>
    <database minversion="3">sqlite</database>
    <executable minversion="3.3" check="gpg --version" pattern="^gpg \(GnuPG\) (2.0.19)">gpg</executable>
  </require>
</info>
```