# Main_Archive

`https://ssamgoo.p-e.kr` 메인 포털(프로젝트 허브) 정적 페이지 저장소입니다.

## 폴더 구조

```text
Main_Archive/
├── .gitignore   # 로컬 하위 서비스 저장소(Omok/, HotdealAI/) 제외 규칙
├── index.html   # ssamgoo.p-e.kr 메인 포털 페이지
└── README.md
```

> 로컬 워크스페이스에서는 `Main_Archive/Omok/`, `Main_Archive/HotdealAI/`를 하위 폴더로 모아 관리하며, 각 서비스는 독립된 GitHub 저장소(`omok-3p-arena`, `hotdeal-ai`)로 분리 운영합니다.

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
   *(실제 운영 리버스 프록시는 오라클 서버 `/etc/caddy/Caddyfile`에서 관리되며, Nginx 참고 설정 `nginx-ssamgoo.conf`는 `HotdealAI/deploy/`에 보관되어 있습니다.)*
