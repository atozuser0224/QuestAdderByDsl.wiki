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
```kotlin
this.register("example", listOf("예제 퀘스트"),Material.GRASS_BLOCK){
                
}
```
register는 퀘스트의 시작을 나타냅니다.
register구문으로 인해 퀘스트가 나눠지니 유의 하십시오

register의 구성요소로는 
1. 퀘스트의 id (중복하지 마십시오.)
2. 퀘스트 시작시 구문
3. 아이템 이름
이 존재합니다.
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

# accept

텍스트 요소와 비슷하지만 더 이상 진행할수 없습니다.
퀘스트를 수락합니다.

# reject

accept와 마찬가지 입니다.
퀘스트를 거절합니다.

# end

```java
end(listOf("this is set at register last part"), 20,"npc", "helpmessage", Material.GREEN_WOOL, "성공"){
                    //success do
                }
```
엔드요소는 레지스터 함수의 가장 아래에 위치해야합니다.

구성요소
1. 메시지
2. 퀘스트를 달성하기 위한 목표의 갯수
3. npc의 이름
4. 메시지2
5. 아이템
6. 아이템이름
# 달성요건
```kotlin
val qm = Bukkit.getPluginManager().getPlugin("QuestManager") as QuestManager
```
퀘스트 매니저를 호출한뒤 

   qm.addingquest구문 실행
   겁나 중요한거 addquest는 실행하면 안됨
   이벤트는 [링크](https://github.com/DevSrSouza/KotlinBukkitAPI/wiki/Event-as-a-lambda) 참조
# 중요

![image](https://github.com/atozuser0224/QuestAdderByDsl/assets/124233192/40268eed-ec5a-47b9-bca9-c11fd58403a6)
이거 바꾸시고 
![image](https://github.com/atozuser0224/QuestAdderByDsl/assets/124233192/5607eebb-e6f2-4296-a870-fee70f904aeb)
이것도 바꿔주세요
