# 문자

대화 중 대화에 관한 내용이 나온다


# 사용법
id | scenarioId | type | message | option
-- | -- | -- | -- | --
5 | start | text | 임무를 위한 지원품입니다 | item:item1/item2,itemUse:item3
6 | start | text | 시나리오 추가 | item:item7,addScenario:953-1
7 | start | text | 파트너 추가  | flag:partner_953,flag:953_1,addScenario:953-2


## id
각 시나리오안에서만 사용되는 id

## scenarioId
시나리오를 구분하는 id
scenarioId+id같은 형식으로 두가지키를 조합하여 유니크키를 만들어 사용

## type
시나리오의 속성

## message
화면에 출력되는 문자

## option
각 옵션은 여러가지가 들어갈 수 있고 옵션별로 각각 ','를 구분자로 사용한다

> item:{itemId}/{itemId}/{itemId}
item:이후에 '/'로 구분된 {itemId}중 하나를 획득한다

```
//item1를 획득
item:item1

//item1, item2, item3중 하나를 획득 확율은 같음
item:item1/item2/item3
```

> itemUse:{itemId}
{itemId}를 인벤토리에서 삭제 한다.
보통 사용의 의미로 사용


```
//item1, item2, item3중 하나를 획득 확율은 같음
item:item1/item2/item3
```

### itemUse
### addScenario
### flag
### sound:{file}
{file}안에 있는 음원 파일을 재생한다
