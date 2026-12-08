# huntbae-apex-redirect

`huntbae.com`(www 없는 주소)으로 들어온 방문자를 `https://www.huntbae.com`으로 넘겨 주는 한 장짜리 페이지입니다.

- 본 사이트(www.huntbae.com)는 Google Sites에 있고, Google Sites는 www 없는 주소에 HTTPS를 제공하지 않습니다.
- 이 저장소는 GitHub Pages로 `huntbae.com`에 HTTPS 인증서를 붙이고, 경로를 유지한 채 www 주소로 이동시킵니다.
  - 예: `huntbae.com/gov-support` → `https://www.huntbae.com/gov-support`
- `index.html`과 `404.html`은 같은 내용입니다. 하위 경로로 들어와도 이동되게 하려는 것입니다.
- DNS: `huntbae.com` A 레코드 4개 → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
