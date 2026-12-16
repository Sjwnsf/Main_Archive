# Main_Archive

`https://ssamgoo.p-e.kr` 메인 포털(프로젝트 허브) 정적 페이지 저장소입니다.

## 폴더 구조

```text
Main_Archive/
├── index.html   # ssamgoo.p-e.kr 메인 포털 페이지
└── README.md
```

## 오라클 서버 배포 방법 (`/var/www/ssamgoo-portal`)

1. 서버에서 저장소 클론 (최초 1회):
   ```bash
   cd /home/ubuntu
   git clone https://github.com/Sjwnsf/Main_Archive.git
   ```
2. 포털 페이지 반영:
   ```bash
   cd /home/ubuntu/Main_Archive
   git pull origin main
   sudo mkdir -p /var/www/ssamgoo-portal
   sudo cp index.html /var/www/ssamgoo-portal/index.html
   ```
   *(통합 Nginx 설정 `nginx-ssamgoo.conf`는 `HotdealAI/deploy/`에서 관리됩니다.)*
