### booleanParam
> The booleanParam define
```
booleanParam(name: 'isBuildParent', defaultValue: false, description: '父工程')
```
> When I write Jenkinsfile using scripted pipeline, find that it's error like this
```
script {
    def parent = false
    parent = '${isBuildParent}'
}
```
> or like this
```
script {
    def parent = false
    parent = ${isBuildParent}
}
```
> finaly, I find it can be written like this
```
script {
    def parent = 'false'
    parent = "${isBuildParent}"
}
```
### parameters 
> The param defined like this
```booleanParam(name: 'is-build-parent', defaultValue: false, description: '父工程')```
> And in "steps", using like this is wrong.
```
script {
    def parent = 'false'
    parent = "${is-build-parent}"
}
```
> The name should be defined like "isBuildParent"