```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <script src="https://code.jquery.com/jquery-3.1.0.js"></script>
  <script src="https://unpkg.com/vue"></script>
  <meta name="viewport" content="width=device-width">
  <title>vue study</title>
</head>
<body>
  <div id="root">
    <div>
          <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> count + </button>
    </div>
    <child :count="count"></child>
  </div>
  
  <script id="childTemplate" type="text/temlate">
  <div>
    <div>
      <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> count + </button>
    </div>
    <grand-child :count="count"></grand-child>
   </div>
  </script>

   <script id="grandChildTemplate" type="text/temlate">
  <div>
    <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> count + </button>
  </div>
  </script>

  <script>
    var eventBus = new Vue();
    var grandChild = Vue.extend({
      template : "#grandChildTemplate"
      , props : ["count"]
      , data : function () {
         return {
            name : "GRAND CHILD"
         }
      }
      , methods : {
        increase : function () {
          eventBus.$emit("increse")
        }
      }
    });

    var child = Vue.extend({
      template : "#childTemplate"
      , props : ["count"]
      , components : {
        "grand-child" : grandChild
      }
      , data : function () {
         return {
            name : "CHILD"
         }
      }
      , methods : {
        increase : function () {
          eventBus.$emit("increse");
        }
      }
    });
    
    
    var root = new Vue({
      el : "#root"
      , components : {
        "child" : child
      }
      , data : function (){
        return {
          name : "ROOT"
          , count : 0
        }
      }
      , methods : {
        increase : function () {
          this.count ++;
        }
      }
      , created : function () {
        eventBus.$on("increse", this.increase)
      }
    });
  
  </script>
</body>
</html>
```