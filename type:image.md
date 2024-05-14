# 이미지

대화 중 이미지 관련 셀에 대한 설명
16:9를 권장사용

# 사용법
id | scenarioId | type | message | option
-- | -- | -- | -- | --
1 | start | image | supervisor |  shake,sound:DM-CGS-43

## id
각 시나리오안에서만 사용되는 id

## scenarioId
시나리오를 구분하는 id
scenarioId+id같은 형식으로 두가지키를 조합하여 유니크키를 만들어 사용

## type
시나리오의 속성

## message
이미지 파일명

## option
각 옵션은 여러가지가 들어갈 수 있고 옵션별로 각각 ','를 구분자로 사용한다

### shake
이미지가 흔들리는 효과를 준다

### sound:{file}
{file}안에 있는 음원 파일을 재생한다
