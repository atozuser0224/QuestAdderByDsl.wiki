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


# Register















# text
```kotlin
text(listOf("run third"),Material.BOW,"third"){
     accept(Material.GREEN_WOOL,"it in third as select button")
     reject(Material.RED_WOOL,"it in third as reject button")
}
```
text는 퀘스트의 진행경로를 나타냅니다.
text내부의 요소들은 갯수에 맞춰 정렬되며 text내부에 text를 넣을수 있습니다.

text의 구성요소로는 
1. 문자열 리스트
2. 표시할 아이템
3. 아이템 이름
이 존재합니다.