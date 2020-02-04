## Fix backend webservices address

The address of the backend webservices is set here: https://github.com/projekt-opal/web-ui/blob/master/webservice/axios-dataSets.js
During the docker-compose build, the address is maybe not set, which results in the following data:

```
import axios from 'axios';

const instance = axios.create({
    baseURL:''
});

export default instance;
```

To fix this, you can use the following commands:

* `docker-compose up -d`  
  `docker exec --interactive --tty frontend /bin/bash`
  
* `apt-get update`  
  `apt-get install nano`  
  `nano webservice/axios-dataSets.js`

```
import axios from 'axios';

const instance = axios.create({
    baseURL:'http://localhost:8081/'
});

export default instance;
```