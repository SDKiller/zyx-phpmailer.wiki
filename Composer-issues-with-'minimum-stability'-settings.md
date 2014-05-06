Though it is stated in some composer.org google group threads that it is 'not a bug, its a feature', such behaviour adds frustration as composer's docs are not so clear at the topic.

Say you have such string in composer.json in your project root:

```
"minimum-stability": "dev",
```

and in require section of your extension's composer.json you have:

```
"phpmailer/phpmailer": "@stable"
```

Because of the root 'minimum-stability' settings the '@stable' wildcard will be ignored and dev-master will be installed.
A workaround is to state version number explicitly like ```v5.2.7```


**And vice versa:**

in your project root:

```
"minimum-stability": "beta",
```

and in require section of your extension's composer.json:

```
"phpmailer/phpmailer": "dev-master"
```

guarantees you composer error on install unless you explicitly add

```
"phpmailer/phpmailer": "dev-master"
```

to the require section of composer.json in your project root.


Spent some time, struggling with Composer and googling.
I suppose they should have more informative docs.
