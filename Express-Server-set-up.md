```
/************ packages ***************/
var logger      = require('morgan');
var express     = require('express');
var hbs         = require('hbs');
var bodyParser = require('body-parser');

/************ external files *********/
var data       = require(./data);

/******** app settings ***************/
var app         = express();

/************** log ******************/
app.use( logger('dev'));
app.use(bodyParser.urlencoded({
  extended: true
}));

/************* Views ****************/
app.set('view engine', 'hbs');
app.set('views', './views/todos');


/******GET, POST, PUT, DELETES *******/







/*************************************/


/*************SERVER*******************/
var port        = process.env.PORT || 3000;
app.listen(port, function() {
  console.info('Server Up -- Ready to serve hot todos on port', port,"//", new Date())
});


```