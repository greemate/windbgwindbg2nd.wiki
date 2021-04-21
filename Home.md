# VirtualKD를 통한 라이브 커널 디버깅 실패시(p141)
* 윈도우 10 최신 버전에서 책에서 소개한 VirtualKD-3.0이 정상 동작하지 않는 증상이 확인됐습니다.
* [VirtualKD-3.0 프로젝트](https://github.com/sysprogs/VirtualKD)에서 최신 O/S 버전에 대한 지원이 없는 것이 원인입니다.
* 이 문서에서는 라이브 커널 디버깅 실습을 위해 우회 방안을 소개합니다.

## VirtualKD-Redux 사용
* 윈도우 10의 최신 버전까지 지원하는 오픈 프로젝트입니다.
* VirtualKD-3.0과 사용법은 완전히 동일합니다.
* 다운로드 링크
  * https://github.com/4d61726b/VirtualKD-Redux
* 설치 방법 튜토리얼 영상
  * https://github.com/4d61726b/VirtualKD-Redux/blob/master/VirtualKD-Redux/Docs/Tutorial.md

## VMWare Workstation Pro Trial 사용
* VirtualBox 사용시 버전에 따라 라이브 커널 디버깅 설정이 정상적으로 되지 않을 수 있습니다.
* VirtualBox나 VMWare Player 등의 가상 머신에서 문제가 있다면 VMWare Workstation Pro 체험판으로 시도해 보세요.
* VMWare Workstation Pro 에서는 모든 최신 O/S 버전에서 정상 동작이 확인됩니다.
* 다운로드 링크
  * https://www.vmware.com/go/getworkstation-win

## UEFI 펌웨어 비활성화
* VMWare Player 등에서 가상 이미지 추가시 UEFI 펌웨어가 활성화됩니다.
* UEFI 펌웨어 활성화시 VirtualKD 드라이버 로드에 실패할 수 있습니다.
* UEFI 비활성화 방법(국내 블로그)
  * https://itons.net/vmware-player-uefi-%EB%B3%B4%EC%95%88-%EB%B6%80%ED%8C%85%EC%97%90%EC%84%9C-bios-%EB%A1%9C-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0/

