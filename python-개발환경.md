## 개발환경 구축

House142의 개발환경 설정방법을 설명합니다.
개발환경은 OS X(El Capitan)를 기준으로 합니다.

### 사전 설치

#### Xcode
App Store를 열어 Xcode를 설치
`$   sudo xcode-select --install`  (http://macnews.tistory.com/4243)

#### homebrew (http://brew.sh/)

OS X용 패키지 관리자
Homebrew는 Apple에서 제공하지 않는 유용한 패키지 관리

 - $ brew install [package name]
 - $ brew update

> $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### git(https://git-scm.com/)
El capitan에는 기본적으로 git 2.8.4 버전이 설치되어있다. 
위의 사이트에서 osx 용 설치파일을 이용해 최신버전을 설치한다.

### Oh My ZSH

편리한 기능이 많은 shell(이걸 설치하는 것은 개취!)

`brew`와 `zsh`가 설치되어있어야함.

```
$ which zsh               #쉘의 위치를 확인한다.
/bin/zsh

$ chsh -s /bin/zsh    #기본 쉘을 변경한다.

$ chsh -s `which zsh`     #위 두 개의 명령을 하나로 줄일 수도 있다.
```
`/etc/shells`(sudo 필요)를 vi로 열어 /bin/zsh를 가장 위에 두고 쉘에 재 로그인 하면 zsh로 변경된다.

Oh My Zsh 설치
```
$ curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
```
이거 하다가 `“Agreeing to the Xcode/iOS license requires admin privileges, please re-run as root via sudo.”`
이러한 에러가 난다면 Xcode를 실행 후 Agree 해주고 다시 시도해보면 잘 됨ref)http://stackoverflow.com/questions/26197347/agreeing-to-the-xcode-ios-license-requires-admin-privileges-please-re-run-as-r

agnoster(https://gist.github.com/agnoster/3712874) 테마 설치
 - [Ubuntu Mono Derivative Powerline Font](https://github.com/powerline/fonts/archive/master.zip)를 다운로드 한다.
 - 압축을 푼 후 `fonts-master\UbuntuMono` 폴더의 4개의 ttf 파일을 더블클릭하여 폰트에 추가한다.
 - iterm의 환경설정 profile에서 폰트 변경(Ubuntu Mono Derivative Powerline Font)
 - http://ethanschoonover.com/solarized 에 접속해서 최신 버전 다운로드
 - 압축을 풀고 “iterm2-colors-solarized” 디렉터리 내로 이동
 - `Solarized Dark.itermcolors` 파일을 실행시켜 테마 등록
 - 추가 후 나타나는 설명대로 iTerm2을 실행 시키고 아래 설정으로 이동
     iTerm > Preferences > Profiles > Colors > Load Presets > Solarized Dark 선택
 - ~/.zshrc 파일을 열어 `ZSH_THEME="agnoster"` 로 변경한다. (재시작해야 적용됨)
 - DEFAULT_USER=“$USER” 추가
 
>ref
> - https://nolboo.kim/blog/2015/08/21/oh-my-zsh/
> - https://medium.com/@genealabs/agnoster-theme-on-os-x-391d60effaf6#.1hjjkytbd
> - http://blog.freezner.com/archives/1255
> - terminal prompt prefix 변경 : http://stackoverflow.com/questions/26229576/modify-bash-prompt-prefix-in-osx-terminal
> - http://guswnsxodlf.github.io/blog/develop/pyenv-virtualenv-autoenv



### 기타 툴
 - 반디집
  - https://www.bandisoft.co.kr/bandizip/x/
  - 압축 프로그램(Zip, 7z, tar, rar 등)