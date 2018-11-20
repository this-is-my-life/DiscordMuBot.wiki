Welcome to the DiscordMuBot wiki!
### 뮤봇의 작동을 위한 값들입니다! 소스 수정시 참고하세요!
-----------------------------------------------------------
#### 기본요구값 - 뮤봇의 동작을 위하여 **꼭** 필요한 값들입니다 
**muto**
> DISCORD API에 접속하기위한 코드입니다
>> https://discordapp.com/developers 에서 발급하실 수 있습니다

**muai**
> DIALOGFLOW를 이용한 채팅 코드입니다
>> http://dialogflow.com/ 에서 발급하실 수 있습니다

**prefix, defaultPrefix**
> 호출명과 기본값입니다
>> 호출명란, 봇을 사용할때 (호출명)(명령어)순으로 사용할때의 호출어 값입니다
>> 즉, mu!help에서 mu!는 호출명 help는 명령어입니다

#### 저장문서 호출 - 중요한 값을 저장하기위한 저장문서들을 호출합니다
**prefixes**
> 각자 다른 서버에서 저장한 호출명을 저장하기위한 문서입니다
>> 문서의 경로 기본값은 (/Saved/ServersPrefix.json)입니다

**mute**
> 게임시 유저의 코인을 저장하기위한 문서입니다
>> 문서의 경로 기본값은 (/Saved/UsersCoin.json)입니다 

#### 모듈호출 - 뮤봇을 동작을 보조하기 위한 모듈을 호출합니다
**API**
> 가장 중요한 모듈로서 DISCORD API에 접속하기 위한 모듈입니다
>> 저희 뮤봇은 API에 접속하기 위하여 Discord.js 모듈을 사용중입니다

**cmds**
> node.js의 파일시스템("fs")입니다.
>> 주로 커멘드 파일(/muc 디렉터리)를  불러오기위한 모듈입니다
>> 그 외에도 뮤트코인 저장문서 호출, 프리픽스 저장문서 호출등을 담당합니다

**apiai**
> Google에서 제작한 Dialogflow를 호출하여 muai값을 받아 ai값으로 넘깁니다
>> Dialogflow를 호출함으로서 인공지능을 사용하여 지능을 가진 메세징이 가능해 집니다
>> 그 외에도 mu!심심해, mu!안녕 등을 담당합니다

#### 명령어 호출 - 뮤봇의 뇌! 명령어를 호출합니다
**jsfile**
> (/muc/) 디렉토리에 존제하는 파일중 .js 확장자를 가진 파일만을 지칭합니다
>> 예시로 /muc/help.js가 있을때 help.js는 jsfile에 속합니다

**filename(s)**
> (/muc/) jsfile들의 이름중 .js를 뺀 이름값입니다
>> 예시로 /muc/help.js가 있을때 help가 filename에 속합니다

#### 클라이먼트 호출 - 뮤봇의 몸! 클라이먼트를 호출합니다
**mu**
> 뮤봇 자기 자신을 지칭하는 값입니다!
>> 당연히 가장 중요하겠죠?

#### 사용자 입력 정보 추출 - 사용자가 입력한 정보를 간추리고 추출합니다
**input**
> 입력값입니다! 이 값은 아무런 과정없이 입력된 그대로를 지칭합니다!

**msgAr**
> input값을 스페이스바(" ")로 나눈 값들입니다!
>> 예를 들어 mu!sayd Test가 input값일때 mu!sayd와 Test는 msgAr에 들어갑니다

**i**
> msgAr중 맨 앞 값을 말합니다
>> 즉, mu!sayd와 Test가 msgAr일때 mu!sayd는 i값 입니다

**pars**
> 이번엔 반대로 msgAr중 맨 앞 값이 아닌 모든 값을 말합니다
>> 즉, mu!sayd와 Test와 테스트와 ㅎㅇ가 msgAr일때 Test, 테스트, ㅎㅇ는 pars에 들어갑니다

**verify**
> 앞서 말한 i값에서 쩌어어 앞에서 말한 prefix를 제외한 값을 말합니다
>> 즉, mu!sayd가 i값일때 prefix인 mu!를 제외하여 sayd라는 값은 verify값입니다
>> 이렇게 하여 프리픽스와 pars를 제외한 명령어 부분을 알아넸네요!

#### 명령어 실행! - 음... 이건 행동이 되겠네요
**cmdFile**
> 앞서 말한 verify값을 가진 명령어를 실행합니다!
>> 정확하게는 cmdFile.run을 사용해서 실행하죠
>>> 물론 mu, input, pars 값들을 같이 보냅니다!

**aiRequest**
> 앞서 말한 verify값을 가지고 Google의 Dialogflow에 보냅니다!
>> 이로서 인공지능을 가지게 되어 input값의 대한 대답을 하게됩니다!

###### 여기까지 뮤봇의 값들을 알아봤습니다. 하지만, 이 글은 요약의 요약을 한 요약본일 뿐입니다!
> 사용된 소스들
>> [Discord.js](https://discord.js.org/#/): 대부분의 값들을 사용하였습니다
>> [npm:apiai](https://www.npmjs.com/package/apiai): 모든 값들을 사용하였습니다
>> [fs](https://www.npmjs.com/package/fs): 일부분의 값들을 사용하였습니다
> 생략된 값들
>> 뮤트코인 구성값
>> 임베드 이름값