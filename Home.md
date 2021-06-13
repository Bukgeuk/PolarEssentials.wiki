# PolarEssentials Guide
[**PolarEssentials**](https://github.com/Bukgeuk/PolarEssentials) 플러그인 가이드에 오신 것을 환영합니다!

## 커맨드
### /now
현재 게임 내 시간을 보여줍니다

### /dm \<Player> \<Message>
다른 유저에게 개인 메시지를 보냅니다

### /spawn
스폰 장소로 이동합니다

### /setspawn
현재 위치를 스폰 장소로 설정합니다  
**(권한 필요)**

### /back
이전 장소로 돌아갑니다

### /tpa \<Player>
다른 유저에게 텔레포트 요청을 보냅니다  
(본인이 상대에게 이동)

### /tpahere \<Player>
다른 유저에게 텔레포트 요청을 보냅니다  
(상대가 본인에게 이동)

### /tpaccept
텔레포트 요청을 수락합니다

### /tpdeny
텔레포트 요청을 거절합니다

### /home \<Name>
자신이 설정한 집으로 이동합니다  
<Name>을 비워두면 home으로 입력됩니다

### /sethome \<Name>
현재 위치를 집으로 설정합니다  
<Name>을 비워두면 home으로 입력됩니다

### /delhome \<Name>
집을 삭제합니다
<Name>을 비워두면 home으로 입력됩니다

### /homes
설정해둔 집의 목록을 보여줍니다

### /timer [ start | remove | list ]
보스바 타이머를 시작, 삭제 또는 목록을 보여줍니다  
색상은 대문자로 입력해야 합니다  
**(권한 필요)**

### /motd <Text>
서버의 motd를 변경합니다  
**(권한 필요)**

## 인챈트 
인챈트 된 같은 종류의 장비를 합치면 인챈트도 합쳐집니다.
- **같은 레벨일 경우** : 인챈트의 레벨이 1 증가합니다
- **다른 레벨일 경우** : 더 높은 레벨의 인챈트가 적용됩니다
- **하나의 무기에만 인챈트가 있을 경우** : 인챈트가 추가됩니다

## config.yml
### welcome-message: String
유저가 처음 서버에 들어왔을 때 표시될 메시지

### motd: String

### use-colored-chat: Boolean
채팅에 색상 코드를 사용할 수 있는지
- &d 등의 기존 방식 사용 가능
- ${#000000} 형식으로 hex코드 사용 가능

### tpa-request-expiration: Int
tpa 요청의 만료 시간

### home-limit: Int
사용할 수 있는 집의 개수

### use-combine-enchantments: Boolean
인챈트 합치기를 사용할 것인지

### combine-enchantments-limit: Int
합쳐지는 최대 인챈트 레벨