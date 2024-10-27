# PC 모션 리스트

Blender 작업 이후 FBX로 Unity Import 후 클립 이름/구간 입력한 후 최종 커밋 부탁드립니다.

클립 이름은 [유닛 이름]_[모션 이름]을 모두 소문자로 지정해주세요(ex. cat_crouch_move). 길이 = 60FPS를 상정한 프레임 수입니다.

이전/이후 모션은 특별히 정해져 있는 경우만 기입합니다. 기능이나 컨셉 레퍼런스 GIF가 있는 경우 페이지 내용물로 들어갑니다.

[개발 계획서](https://docs.google.com/document/d/1OQHwCGi4vtmS3kuJLsvitSfkEXGeeH-EafiW1Pl6478/edit?tab=t.0)의 PC 액션과 구성이 동일합니다. 전환 모션은 사용하지 않고, 아주 짧은 유니티 내 블렌딩으로만 처리합니다.

모든 모션은 제자리에서 일어납니다. 루트 이동량이 들어가지 않습니다.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/paul1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/paul1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


이름 | 태그 | 길이 | 루프 | 이전 모션 | 이후 모션 | 텍스트
-- | -- | -- | -- | -- | -- | --
Idle | 기본 | 60 | Yes |   |   | 움직임 없이 가만히 서 있는 모션입니다.
Move | 기본 | 60 | Yes | Idle |   | 걷기 모션입니다.
Jump | 기본 | 60 | Yes | Idle |   | 체공 상태의 한 자세만 루프하는 자세입니다. (ex. 마리오면 한 손 위로 치켜든 고정된 자세)
Attack | 기본 | 30 | No | Idle |   | 전방을 한쪽 손으로 할큅니다.  판정 범위는 VFX로 표기하니   실제로 손이 크게 앞으로 나갈 필요는 없습니다.
Crouch | 기본 | 60 | Yes | Idle |   | 몸을 숙여 양 손을 바닥에 댄 빵굽는 자세입니다.
Stretch | 기본 | 60 | Yes | Idle |   | 양팔을 위로 치켜들어 만세하고 있는 자세입니다. 늘리는 기능 자체는 엔진 내에서 처리합니다. 어느 본을 움직여야 상체를 세로로   늘리고 줄일 수 있는지만 알려주세요.
Run | 기본 | 60 | Yes | Attack |   | 달리기 모션입니다.
CrouchJump | 웅크리기 파생 | 30 | No | Crouch | Jump | (계획서 롱 점프) Crouch 자세에서 네 발과 꼬리를 모두 아래로 곧게 뻗은 채 튀어 오릅니다. 4족→2족 전환이 자연스럽도록   마지막 10프레임엔 서서히 상체를 듭니다.
CrouchMove | 웅크리기 파생 | 60 | Yes | Crouch |   | (계획서 포복) Crouch 자세에서 꼼지락 거리며 조금씩 앞으로 이동하는 모션입니다.
CrouchLongJump | 웅크리기 파생 | 60 | No | CrouchMove | (계획서 멀리뛰기) 네 발로 앞을 향해 점프합니다.
CrouchTackle | 웅크리기 파생 | 30 | No | Crouch |   | CrouchLongJump와 유사하지만 더 짧고, 양손으로 전방을 할퀴며 뛰어듭니다.
JumpAttack | 점프 파생 | 30 | No | Jump | Jump | Attack과 동일하지만 하체 움직임이 없습니다. 혹시 Attack에 발을 구르는 동작이 들어갈 수도 있으니 분리해뒀습니다. 모션   공유 가능한 형태면 삭제해주세요.
JumpTakeDownReady | 점프 파생 | 30 | No | Jump |   | 상체를 숙이고 등을 굽혀 4족 보행 상태가 되며 다음 동작을 준비합니다.
JumpTakeDown | 점프 파생 | 60 | Yes | JumpTakeDownReady | Jump | 대각선 아래를 향해 몸을 뻗고 있는 자세입니다.
JumpTackle | 점프 파생 | 30 | No | JumpTakeDownReady | Jump | CrouchTackle과 동일한 동작이지지만 이전 동작에서 차이가 크게 생기면 초반부가 다르게 들어가는 게 나을 것 같아   분리해뒀습니다. 모션 공유 가능한 형태면 삭제해주세요.
JumpScratch | 점프 파생 | 60 | Yes | Jump |   | 한쪽 손의 발톱으로 벽을 긁으며 서서히 떨어지는 자세입니다.
JumpScratchJump | 점프 파생 | 30 | No | JumpScratch | Jump | 벽차기입니다. 짧게 재생 후 바로 일반 점프로 이어집니다.
StretchMove | 늘리기 파생 | 60 | Yes | Stretch |   | Stretch 자세를 유지하며 걷는 모션입니다.
StretchJump | 늘리기 파생 | 60 | Yes | Stretch |   | Stretch 자세에서 큰 차이 없는 점프 자세입니다. 발 끝을 세우거나 손을 더 위로 두는 등의 작은 변화만 필요합니다.
StretchShrink | 늘리기 파생 | 30 | No | Stretch |   | 20프레임까지 엔진 내에서 줄어들기를 실행하고, 마지막   10프레임 동안 줄어든 탄성으로 살짝 위로 점프합니다.      Stretch자세를 유지하다가 20프레임 지점에 물리적 충격으로 살짝 떨리면 좋을 듯합니다.



</body>

</html>

