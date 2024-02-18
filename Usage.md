```java
       kQuest {
            this.register("example", listOf("예제 퀘스트"),Material.GRASS_BLOCK){
                text(listOf("run first"),Material.GREEN_WOOL,"§l§a확인"){
                    text(listOf("run second"),Material.BOW,"second"){
                        accept(Material.GREEN_WOOL,"it in second as select button")
                        reject(Material.RED_WOOL,"it in second as reject button")
                        text(listOf("run third"),Material.BOW,"third"){
                            accept(Material.GREEN_WOOL,"it in third as select button")
                            reject(Material.RED_WOOL,"it in third as reject button")
                        }
                    }
                }
                end(listOf("this is set at register last part"), 20,"npc", "helpmessage", Material.GREEN_WOOL, "성공"){
                    //success do
                }
            }
        }
```