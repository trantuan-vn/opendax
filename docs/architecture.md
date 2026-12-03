# Kiến trúc OpenDAX

OpenDAX là một sàn giao dịch nhiều service. Người dùng chỉ thấy một domain. Traefik chia đường theo URL, Envoy chia API, rồi Peatio và Barong dùng chung database, hàng đợi và node blockchain.

Cấu hình gốc nằm ở `config/app.yml`. `rake render:config` sinh file trong `compose/` và `config/` từ `templates/`. `rake service:all` bật proxy, backend, app, frontend, Tower, mailer và daemon. Cryptonode, Superset, Arke và monitoring là nhóm tùy chọn, bật bằng `rake service:<tên>`.

## Đường request

```mermaid
flowchart TB
  user["Trình duyệt"]

  subgraph edge ["Cổng vào"]
    traefik["Traefik<br/>www.app.local"]
    envoy["Envoy gateway"]
  end

  subgraph ui ["Giao diện"]
    frontend["Frontend"]
    tower["Tower /tower"]
    superset["Superset"]
  end

  subgraph api ["API"]
    barong["Barong<br/>đăng nhập và người dùng"]
    peatio["Peatio<br/>sổ lệnh, số dư, nạp rút"]
    applogic["Applogic"]
    rango["Rango<br/>WebSocket"]
  end

  user --> traefik
  traefik -->|"/"| frontend
  traefik -->|"/tower"| tower
  traefik -->|"/api, /admin, /assets"| envoy
  traefik -->|"superset.app.local"| superset

  envoy -->|"mọi request đều hỏi /api/v2/auth"| barong
  envoy -->|"/api/v2/barong"| barong
  envoy -->|"/api/v2/peatio, /admin, /assets"| peatio
  envoy -->|"/api/v2/applogic"| applogic
  envoy -->|"/api/v2/ranger"| rango
  frontend -->|"gọi API và WebSocket"| envoy
  tower -->|"gọi API"| envoy
```

Frontend và Tower là trang tĩnh. Mọi lệnh thật đi qua Envoy. Envoy hỏi Barong trước để biết phiên đăng nhập còn hợp lệ, rồi mới chuyển tới Peatio, Applogic hoặc Rango.

Route của Envoy nằm trong `config/gateway/envoy.yaml`:

| Prefix | Service |
| --- | --- |
| `/api/v2/barong` | Barong, cổng 8001 |
| `/api/v2/peatio`, `/admin`, `/assets/` | Peatio, cổng 8000 |
| `/api/v2/applogic` | Applogic, cổng 8081 |
| `/api/v2/ranger/public`, `/api/v2/ranger/private` | Rango, WebSocket, cổng 8080 |
| `/api/v2/auth` | Barong, kiểm tra phiên cho mọi request |
| `/api/v2/finex` | Finex API, chỉ khi bật Finex |
| `/api/v2/arke` | Arke, cổng 8081 |

## Dữ liệu và worker

```mermaid
flowchart LR
  subgraph apps ["Ứng dụng"]
    barong["Barong"]
    peatio["Peatio"]
    applogic["Applogic"]
    rango["Rango"]
  end

  subgraph workers ["Worker"]
    sidekiq["Barong Sidekiq"]
    mailer["Mailer"]
    listener["Applogic listener"]
    matching["Matching"]
    orderProc["Order processor"]
    tradeExec["Trade executor"]
    chain["Blockchain"]
    deposit["Deposit"]
    address["Deposit address"]
    withdraw["Withdraw"]
    cron["Cron"]
    upstream["Upstream"]
    influxw["Influx writer"]
  end

  subgraph data ["Hạ tầng dùng chung"]
    mysql["MySQL"]
    redis["Redis"]
    rabbit["RabbitMQ"]
    vault["Vault"]
    influx["InfluxDB"]
  end

  subgraph nodes ["Node"]
    parity["Parity Kovan"]
    bitcoin["Bitcoin testnet"]
    litecoin["Litecoin"]
  end

  barong --> mysql
  barong --> redis
  barong --> vault
  peatio --> mysql
  peatio --> redis
  peatio --> vault
  applogic --> mysql
  applogic --> redis

  barong --> rabbit
  peatio --> rabbit
  rabbit --> sidekiq
  rabbit --> mailer
  rabbit --> listener
  rabbit --> matching
  rabbit --> orderProc
  rabbit --> tradeExec
  rabbit --> chain
  rabbit --> deposit
  rabbit --> address
  rabbit --> withdraw
  rabbit --> cron
  rabbit --> upstream
  rabbit --> influxw
  rabbit --> rango

  matching --> mysql
  orderProc --> mysql
  tradeExec --> mysql
  chain --> parity
  chain --> bitcoin
  deposit --> parity
  deposit --> bitcoin
  address --> parity
  address --> bitcoin
  withdraw --> parity
  withdraw --> bitcoin
  chain -.-> litecoin
  deposit -.-> litecoin
  withdraw -.-> litecoin
  influxw --> influx
  peatio --> influx
```

RabbitMQ là trục giữa API và worker. Peatio nhận lệnh rồi đẩy vào hàng đợi. Matching khớp lệnh. Order processor và trade executor ghi sổ. Blockchain, deposit và withdraw nói chuyện với node. Influx writer ghi dữ liệu thị trường để vẽ chart. Mailer và Applogic listener nhận sự kiện người dùng từ Barong.

Vault giữ khóa ví và token của từng service. MySQL giữ người dùng, số dư và lệnh. Redis giữ phiên và bộ nhớ tạm.

## Nhóm không nằm trên đường giao dịch chính

- **Finex** là engine khớp lệnh thay thế. `finex.enabled` trong `config/app.yml` đang là `false`, nên stack dùng matching, order processor và trade executor. Envoy vẫn có route `/api/v2/finex`, nhưng không có container Finex. Bật Finex thì thay ba worker khớp lệnh bằng `finex-engine` và `finex-api`.
- **Arke** là bot tạo thanh khoản. Envoy có route `/api/v2/arke` tới host `arke`. File compose đặt service tên `arke-maker`.
- **Giám sát:** `node_exporter` và `cadvisor` nằm trong `compose/monitoring.yaml`. cAdvisor cần cgroup của Linux. Docker Desktop trên macOS không cung cấp mount đó.
- **Applogic Sidekiq** được khai báo trong `compose/daemons.yaml`. Image `rubykube/applogic` hiện tại không có lệnh `sidekiq`. Listener của Applogic lắng nghe sự kiện `account.created`.

## File chính

| Việc | File |
| --- | --- |
| Cấu hình gốc | `config/app.yml`, `config/utils.yml` |
| Template sinh ra compose và config | `templates/` |
| Compose đang chạy | `compose/*.yaml` |
| Lệnh bật tắt từng nhóm | `lib/tasks/service.rake` |
| Route API | `config/gateway/envoy.yaml` |
