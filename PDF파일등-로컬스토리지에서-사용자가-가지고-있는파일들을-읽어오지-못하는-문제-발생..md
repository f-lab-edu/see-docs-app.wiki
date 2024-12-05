기존엔 Manifest에서 READ_EXTERNAL_STORAGE설정이 되어있으면 로컬 스토리지의 파일들을 불러 올 수 있었는데

프로젝트 진행중 PDF 등 다양한 파일들을 전혀 읽어오지 못하는 문제가 발생

API30 부터는 MANAGE_EXTERNAL_STORAGE를 설정해줘야 했다.

사용자에게 ACTION_MANAGE_ALL_FILES_ACCESS_PERMISSION 을 요청한뒤 앱을 실행하니 성공적으로 불러와짐