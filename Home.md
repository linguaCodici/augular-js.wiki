Welcome to the augular-js wiki!


Problems I faced during working with angular-js directives:
1. $http:
   the var foundItems in response never gets cleared, instead, it was populated every time a GET request is performed, which could result in incorrect search results

2. directive template html:
   the values that get assigned to the attributes in tag should match:
   *controller variables in index.html page
   *directive scope variables in template.html page