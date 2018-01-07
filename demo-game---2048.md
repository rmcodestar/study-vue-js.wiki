```html
<html>
    <head>
        <script src="https://unpkg.com/vue"></script>
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css">
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>
        <style>
            .game-board {
                border : 4px solid gray;
            }

            .game-board.end {
                opacity: 0.2;    
            }

            .column {
                width: 25%;
                padding: 20px;
                text-align: center;
                vertical-align: middle;
                border-bottom: 2px solid whitesmoke;
                border-right: 2px solid whitesmoke;
            }
            
            .column div { font-size: 16px; font-weight: bold;}
            
            tr .column:last-of-type {
               border-right: 0; 
            }
            
            tr:last-of-type .column {
                border-bottom: 0;
            }
            
            tr {
                height: 25%;
            }
            
            table {
                width: 100%;
                max-width: 500px;
                height: 500px;
            }
            
            .item[data-value='2'] { background-color: #FFFDE7; }
            .item[data-value='4'] { background-color: #FFF9C4; }
            .item[data-value='8'] { background-color: #FFF59D; }
            .item[data-value='16'] { background-color: #FFF176; }
            .item[data-value='32'] { background-color: #FFEE58; }
            .item[data-value='64'] { background-color: #FFEB3B; }
            .item[data-value='128'] { background-color: #FDD835; }
            .item[data-value='256'] { background-color: #FBC02D; }
            .item[data-value='512'] { background-color: #F9A825; }
            .item[data-value='1024'] { background-color: #F57F17; }
            .item[data-value='2048'] { background-color: #FF6F00; }
            
            /*https://www.uplabs.com/posts/material-color-picker*/
    
        </style>
    </head>
    <body>
        <div id="app" class="container">
            <div class="page-header" style="padding: 0 10px 0 10px">
                <div class="btn-group pull-right">
                    <button class="btn btn-default" @click="top">▲</button>
                    <button class="btn btn-default" @click="bottom">▼</button>
                    <button class="btn btn-default" @click="left">◁</button>
                    <button class="btn btn-default" @click="right">▷</button>
                    <button class="btn btn-default" @click="newGame">NEW</button>
                </div>
                <h1>2048</h1>
            </div>
            <div class="text-center">
                <table class="game-board" :class="{'end' : isCompleted}">
                    <tbody>
                        <tr class="row" v-for="(n, y) in 4">
                            <td class="column" v-for="(n, x) in 4" :class="{ 'item' : alive(x, y) }" :data-value="getItem(x,y).value">
                                <div>{{getItem(x, y).value}}</div>
                            </td>    
                        </tr>
                    </tbody>
                </table>
                <div v-show="isCompleted" class="alert alert-success" style="margin-top: 10px;">
                    게임을 성공하셨습니다.
                </div>
            </div>
            <div class="panel panel-default" style="margin-top:10px;">
                <div class="panel-heading">
                    <h4>Debugging</h4>
                </div>
                <div class="panel-body">
                    <div style="margin-top:10px">
                        <label> x : <input type="text" v-model.number="x" style="width: 50px;"/></label>
                        <label> y : <input type="text" v-model.number="y" style="width: 50px;"/></label>
                        <label> value : <input type="text" v-model.number="value" style="width: 50px;"/></label>
                        <button class="btn btn-default" @click="add">add</button> 
                    </div>
                    <div style="border:1px solid gray; padding: 10px; margin: 5px 0 5px 0;"> x: {{x}}, y:{{y}}, value: {{value}}
                        <br>completed: {{completed}}, direction : {{direction}}</div>
                    <div style="border:1px solid gray; padding: 10px;"> items : {{items}}</div> 
                </div>              
            </div>
        </div>
        <script>
            var STATE = {
                "NEW" : "NEW"
                , "DELETED" : "DELETED"
                , "MODIFIED" : "MODIFIED"
            };

            function Item (option) {
                option = option || { value : 2};
                this.x = option.x || 0;
                this.y = option.y || 0;
                this.state = STATE.NEW;
                this.value = option.value;
                this.place = function (x, y) {
                    return (this.x == x && this.y == y);
                }
                this.same = function (otherItem) {
                    return (otherItem.value == this.value);
                }
                this.double = function () {
                    this.value *= 2;
                }
            };

            var app = new Vue({
              el: '#app',
              data: {
                items : []
                , x : 0
                , y : 0
                , value : 0
                , direction : null
                , completed : false
                , MAX_X : 3
                , MAX_Y : 3
                , MIN_X : 0
                , MIN_Y : 0
                , ITEM_BUCKETS : []
              },
              computed : {
                  isCompleted: function () {
                      return this.completed;
                  }  
              },
              methods: {
                 test : function() {
                     var rows = this.items[this.x];
                     Vue.set(rows, this.y, this.value);
                 }
                 , newGame : function () {
                     this.items = [];
                     this.completed = false;
                     this.items.push(new Item({
                         x : 0
                         , y: 0
                         , value : 2
                     }));
                     this.items.push(new Item({
                         x : 0
                         , y: 1
                         , value :1024
                     }));
                     this.items.push(new Item({
                         x : 0
                         , y: 2
                         , value :2
                     }));
                     this.items.push(new Item({
                         x : 0
                         , y: 3
                         , value :2
                     }));
                     
                     this.items.push(new Item({
                         x : 3
                         , y: 3
                         , value :4
                     }));
                     this.items.push(new Item({
                         x : 1
                         , y: 1
                         , value :1024
                     }));
                 }
                 , add : function () {
                     var target= this.getItem(this.x, this.y);
                     var newItem = new Item({
                         x : this.x
                         , y : this.y
                         , value : this.value
                     });

                     if(!$.isEmptyObject(target)) {
                         if(target.same(newItem)) {
                            target.double();                          
                         }
                     } else {
                         this.items.push(newItem);
                     }
                 }
                 , getItem : function (x, y) {
                     var alive = {};

                     for(var index =0; index< this.items.length; index ++) {
                         var item = this.items[index];
                         if(item.place(x, y) && item.state !== STATE.DELETED) {
                             alive = item;
                             break;
                         }
                     } 
                     
                     return alive;
                 }
                 , alive : function (x, y) {
                     var alive = false;

                      for(var index =0; index< this.items.length; index ++) {
                         var item = this.items[index];
                          if( item.place(x, y) && item.state !== STATE.DELETED) {
                             alive = true;
                             break;
                         }
                     }                     
                     
                     return alive;
                 }
                 , top : function () {
                    this.direction = "top";
                    this._excute({
                        base : "x"
                        , ordering: function (target, other) {
                         return target.y > other.y;
                        }
                        , reorder : (function (orderTargets) {
                            var offset = this.MIN_Y;
                             $.each(orderTargets, function(index, item) {
                                if(item.state != STATE.DELETED) {
                                    item.y = offset++;
                                } 
                             }); 
                        }).bind(this)
                    });
                 }
                 , bottom : function () {
                    this.direction = "bottom";
                    this._excute({
                        base : "x"
                        , ordering: function (target, other) {
                         return target.y < other.y;
                        }
                        , reorder : (function (orderTargets) {
                            var offset = this.MAX_Y;
                             $.each(orderTargets, function(index, item) {
                                if(item.state != STATE.DELETED) {
                                    item.y = offset--;
                                } 
                             }); 
                        }).bind(this)
                    });
                     
                 }
                 , left : function () {
                    this.direction = "left";
                    this._excute({
                        base : "y"
                        , ordering: function (target, other) {
                         return target.x > other.x;
                        }
                        , reorder : (function (orderTargets) {
                            var offset = this.MIN_X;
                             $.each(orderTargets, function(index, item) {
                                if(item.state != STATE.DELETED) {
                                    item.x = offset++;
                                } 
                             }); 
                        }).bind(this)
                    })

                 }
                 , right : function () {
                    this.direction = "right";
                    this._excute({
                        base : "y"
                        , ordering: function (target, other) {
                         return target.y < other.y;
                        }
                        , reorder : (function (orderTargets) {
                            var offset = this.MAX_X;
                             $.each(orderTargets, function(index, item) {
                                if(item.state != STATE.DELETED) {
                                    item.x = offset--;
                                } 
                             }); 
                        }).bind(this)
                    })

                 }
                 , _excute : function (rule) {
                     for(var ruleBase = 0; ruleBase <= this.MAX_Y; ruleBase++) {
                         var currentGroup = $.grep(this.items, function (item) {
                             return (item[rule.base] == ruleBase);
                         }).sort(rule.ordering);    

                         for(var index = 0; index < currentGroup.length; index++) {
                             var target = currentGroup[index];

                             if(!target || target.state == STATE.DELETED) {
                                 continue;
                             }

                             var nextTarget = currentGroup[index+1];
                             if(nextTarget && nextTarget.state != STATE.DELETED) {
                                 if(target.same(nextTarget)) {
                                     target.double();
                                     nextTarget.state = STATE.DELETED;
                                 }
                             }

                         }

                         rule.reorder(currentGroup); 
                     }   
                     
                     this._check();
                     
                     this._createNextItem();

                 }
                 , _check : function () {
                     for(var index = this.items.length-1; index >= 0; index --) {
                         var target = this.items[index];
                         if(target.state === STATE.DELETED) {
                             this.items.splice(index, 1);

                         } else if(target.value == 2048) {
                             this.completed = true;
                         }
                     }
                 }
                 , _createNextItem : function () {
                    
                 }
             },
             created: function () {
                  for(var y = 0; y <= this.MAX_Y; y++) {
                      for(var x = 0; x <= this.MAX_X; x++) {
                          this.ITEM_BUCKETS.push({
                              x : x
                              , y : y
                          });
                      }
                  }  
             },
              mounted : function () {
                  this.newGame();
              }
            })
        </script>
    </body>
</html>
```