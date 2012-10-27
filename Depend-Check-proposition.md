XML File 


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


For example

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


Version
-----------

version should be
- Exact ( 1.0.0)
- Wildcard (1.0.*)
- List of comma separted version (1.0.0,1.0.1)
- Range => operator + combination (>=1.0,<1.1)



