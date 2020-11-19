# EDRO Objects: Player
### /EDRO/4.Objects/Write/Listener/Display/Element/Player/Player.php
### Отправка сообщения в плеер:
Для того, чтобы отправить сообщение в HiFiIntelligentClub, начиная с версии 2, можно будет делать это используя метатеги id3 v1, поле COMMENT, в которое нужно записать сообщение следующего вида: DjMsg: Язык сообщения, страна радиостанции(optional): Ваше сообщение.

### Нравится
Для того, чтобы реализовать кнопку "Нравится", мы будем использовать HTTP запросы следующего вида: GET http://stream4.dancewave.online:8080/dance.mp3?like=1.. или POST http://stream4.dancewave.online:8080/dance.mp3 {like:1, from: HiFiIntelligentClub}.

Мы не можем проверить решение сами, так как наш диджейский модуль @radiocreator приболел и заморозил проект, и поэтому надеемся на вашу помощь в выборе: GET или POST. Мы склоняемся к GET, но, возможно, удобнее будет получать POST запрос.

В любом случае, меня зовут Hfic.Samin, и потому что бы ни случилось, мы можем всё сделать сами.

Диджейский софт может как и раньше обрабатывать подключения, впоследствии корректируя их вес, анализируя log файл.

# Events
## 1.Semaphores Sema4 init 
objReality.arrPlayerEvent.bIzAborted			=false;
objReality.arrPlayerEvent.bIzConnecting			=false;
objReality.arrPlayerEvent.bIzCanPlay			=false;
objReality.arrPlayerEvent.bIzCanPlayThrough		=false;
objReality.arrPlayerEvent.bIzError			=false;
objReality.arrPlayerEvent.bIzEndedAudio			=false;
objReality.arrPlayerEvent.bIzHumanEvent			=false;
objReality.arrPlayerEvent.bIzLoadingAudio		=false;
objReality.arrPlayerEvent.bIzListenerPressPlay		=false;
objReality.arrPlayerEvent.bIzPlaying			=false;
objReality.arrPlayerEvent.bIzPausedAudio		=false;
objReality.arrPlayerEvent.bIzStalled			=false;
objReality.arrPlayerEvent.bIzStoppedAudio		=false;
objReality.arrPlayerEvent.bIzWaitingWhilePlaying	=false;
