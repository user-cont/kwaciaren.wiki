# Documentation
![alt text](https://cdn-images-1.medium.com/max/1200/1*n1cCpJiJx_BxSb04avGjnQ.jpeg)

## Possible options for the documentation

### Github wiki
:heavy_plus_sign:
- easy to edit (don't need to create PRs)
- In the same place as source code
- Markdown

:heavy_minus_sign:
- just collaborators can contribute
- Cannot be generated easily

### Github pages
https://pages.github.com/

:heavy_plus_sign:
- Documentation can be stored in the same repository as source code
- docs of all projects are stored under same domain `<orgname>.github.io/<projectname>`
- Markdown 
- (small plus) we can have `<orgname>.github.io` with general info about our team activities in upstream (links to all projects, talks, summer coding etc.)

:heavy_minus_sign:
- We have to build and publish ourselves

### readthedocs.io
:heavy_plus_sign:
- Documentation can be generated and stored in the same repository as source code
- We can verify build in CI

:heavy_minus_sign:
- All our projects have dedicated domains e.g conu.readthedocs.io
  - for packit, we can use packit.dev and redirect
- We have to use .rst, see the snippet from readthedocs web:
*Markdown doesn’t support a lot of the features of Sphinx, like inline markup and directives. However, it works for basic prose content. reStructuredText is the preferred format for technical documentation, please read [this blog post](http://ericholscher.com/blog/2016/mar/15/dont-use-markdown-for-technical-docs/) for motivation*
- currently, readthedocs.io doesn't allow installing packages using installer other than pip, which means if building fails because of any package we cannot do much with it. It happend in conu with enum34 package.