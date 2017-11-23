```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <script src="https://code.jquery.com/jquery-3.1.0.js"></script>
  <script src="https://unpkg.com/vue"></script>
  <script src="https://unpkg.com/vuex@2.0.0"></script>
  <meta name="viewport" content="width=device-width">
  <title>vue study</title>
</head>
<body>
  <div id="root">
    <div>
          <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> increase </button>
    </div>
    <child :count="count"></child>
  </div>
  
  <script id="childTemplate" type="text/temlate">
  <div>
    <div>
      <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> increase  </button>
    </div>
    <grand-child :count="count"></grand-child>
   </div>
  </script>

   <script id="grandChildTemplate" type="text/temlate">
  <div>
    <strong>{{name}}</strong>'s count : {{count}} <button type="button" @click="increase"> increase  </button>
  </div>
  </script>

  <script>
    var eventBus = new Vue();
    var grandChild = Vue.extend({
      template : "#grandChildTemplate"
      , data : function () {
         return {
            name : "GRAND CHILD"
         }
      }
      , computed :  {
        count : function () {
          return this.$store.state.count;
        }
      }
      , methods : {
        increase : function () {
          this.$store.commit("increase", 1);
        }
      }
    });

    var child = Vue.extend({
      template : "#childTemplate"
      , components : {
        "grand-child" : grandChild
      }
      , computed :  {
        count : function () {
          return this.$store.state.count;
        }
      }
      , data : function () {
         return {
            name : "CHILD"
         }
      }
      , methods : {
        increase : function () {
          this.$store.commit("increase", 1);
        }
      }
    });
    
    
    var root = new Vue({
      el : "#root"
      , components : {
        "child" : child
      }
      , store : new Vuex.Store({
        state : {
          count : 0
        }
        , mutations: {
          increase : function (state, number) {
            state.count += number;
          }
        }
      })
      , data : function (){
        return {
          name : "ROOT"
        }
      }
      , computed :  {
        count : function () {
          return this.$store.state.count;
        }
      }
      , methods : {
        increase : function () {
          this.$store.commit("increase", 1);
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