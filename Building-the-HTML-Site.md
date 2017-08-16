Building the site requires that the following are installed.  My most recent attempt used the following:

```
sphinx                    1.6.2                    py36_0  
sphinxcontrib             1.0                      py36_0  
sphinxcontrib-websupport  1.0.1                    py36_0  
pandoc                    1.19.2                        0    conda-forge
nbconvert                 5.2.1                    py36_0  
```

Avoid `pandoc` 1.15 (and maybe 1.14) since it does something goofy with `#` and messes up all the headings and TOC links.