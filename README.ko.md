<div align="center">

<img src="docs/assets/blood.svg" alt="Blood" width="320">

**무엇이든 만들 수 있는, 말도 안 되게 빠른(stupidly fast) 언어.**

[웹사이트](https://blood-lang.org) · [시작하기](#시작하기) · [가이드](docs/guide/README.md) · [예제](examples/README.md)

</div>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a>
</p>

> [!NOTE]
> 비공식 한국어 번역입니다. [2026년 12월 30일 자 영어 README](https://github.com/anomalyco/blood/blob/22c2b339c893b3317a7688b03993e6c2310a35b8/README.md)(커밋 `22c2b33`)를 옮겼습니다. 내용이 서로 다르면 [영어 원문](README.md)을 따르세요.

https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681

> [!WARNING]
> **Blood는 초기 프리알파 단계입니다. 앞으로 많이 바뀌며 1.0 이전에는 하위 호환성을 지원하지 않습니다.**
> 소유권 검사기에는 [알려진 한계](.github/SECURITY.md#what-blood-does-and-doesnt-protect)가 있어 안전하지 않은 코드도 검사를 통과할 수 있습니다. 암호 라이브러리와 TLS에 대해서는 [암호 기술과 TLS](#암호-기술과-tls)를 참고하세요.

Blood는 범용 프로그래밍 언어입니다. 네이티브 코드와 WebAssembly로 컴파일됩니다.

- **증분 검사.** `blood check`는 이전 결과를 재사용하고, `blood test`는 결과가 달라질 수 없는 테스트를 건너뜁니다. 360만 줄에 이르는 Blood 자체 코드에서 컴파일러 함수 한 줄을 고쳤을 때 검사 시간은 약 0.2초였습니다.
- **테스트하기 쉬운 구조.** 함수가 사용하는 서비스(파일 시스템, 시계 등)를 함수 선언에 명시하므로 테스트에서는 다른 구현으로 교체할 수 있습니다. 어떤 구현을 호출할지는 컴파일 시점에 결정됩니다.
  - **속성 기반 테스트**(property-based testing)는 자동으로 생성한 입력값으로 테스트를 실행합니다. 테스트가 실패하면 같은 실패를 재현하는 더 작은 입력값을 찾습니다.
  - **모델 검사**(model checking)는 [`verify`](pkg/verify/) 라이브러리로 유한 모델에서 도달 가능한 모든 상태가 주어진 조건을 만족하는지 확인합니다.
- **메모리 안전성.** Blood는 컴파일 시점에 소유권을 검사합니다. 가비지 컬렉터나 라이프타임 매개변수(lifetime parameter)가 필요하지 않습니다.
- **구조적 동시성(structured concurrency).** 여러 작업을 병렬로 실행하거나, 가장 먼저 끝난 작업의 결과를 사용하거나, 실행 시간을 제한할 수 있습니다. 스코프를 벗어나기 전에 그 안에서 시작한 모든 작업이 끝날 때까지 기다립니다.
- **컴파일 시점의 코드 생성.** `@derive`는 JSON 처리, 명령줄 인터페이스, HTTP 통신에 필요한 코드를 생성합니다.
- **내장 라이브러리(batteries included).** 저장소에 [네이티브 UI, SQL, HTTP 등](#내장-라이브러리) 여러 라이브러리가 들어 있습니다.
- **작은 WebAssembly 모듈.** 자체 벤치마크에 사용한 모듈은 gzip 압축 후 크기가 [Rust 버전보다 25~27% 작습니다](bench/wasm/README.md#size).

## 시작하기

터미널에서 다음 명령을 실행하세요.

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

코딩 에이전트에 다음 프롬프트를 붙여 넣어도 됩니다.

```text
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

| 플랫폼 | 필요한 환경 |
|---|---|
| macOS 15 이상(Apple Silicon) | Xcode Command Line Tools |
| Linux x86-64 | glibc 2.27 이상, Clang 16 이상, Intel Haswell 또는 AMD Zen 이상의 CPU |
| Linux arm64 | glibc 2.27 이상, Clang 16 이상, AWS Graviton2 또는 Raspberry Pi 5 이상의 CPU |
| Windows 10/11 x86-64 | 실험적 지원, [Windows 가이드](docs/windows-bootstrap.md) 참고 |

더 오래된 CPU용으로 빌드하려면 `BLOOD_CPU=generic`을 설정하세요. WebAssembly 빌드에는 `wasm-ld`가 필요합니다. `--target`에 지정할 수 있는 값은 모두 [`docs/targets.md`](docs/targets.md)에 있습니다.

macOS와 Linux에서는 `blood update`로 최신 릴리스를 설치하세요. 프로젝트에 지정된 버전의 컴파일러가 없으면 Blood가 해당 버전을 내려받습니다. Windows에서는 설치 프로그램을 다시 실행해 업데이트하세요.

macOS와 Linux에서 프로젝트를 다른 릴리스로 이전하려면 `blood rewrite --to X.Y.Z`로 변경 사항을 미리 확인하세요. 파일에 반영하려면 같은 명령에 `--apply`를 추가하세요. 자세한 내용은 `blood guide upgrading`을 참고하세요.

Blood는 사용 데이터를 전송하지 않으며 업데이트를 자동으로 확인하지도 않습니다.

v0.0.23부터 Blood는 캐시를 프로젝트 바깥인 `~/.cache/blood`(Windows에서는 `%LOCALAPPDATA%\blood\cache`)에 저장합니다. 캐시 위치를 바꾸거나 용량을 제한하거나 비우는 방법은 [캐시 문서](docs/compiler-workflow.md#the-cache)를 참고하세요.

## 예제

아래 예제 중 하나를 `hello` 프로젝트의 `main.blood` 끝에 붙여 넣고 `blood test`를 실행하세요.

### 테스트에서 서비스 교체하기

이 테스트에서는 `provide`로 `page_size`에 인메모리 파일 시스템을 연결합니다. 테스트가 쓴 파일을 `page_size`가 메모리에서 바로 읽습니다.

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

### 페이지 수 계산 오류 찾기

`page_count`는 행 수를 25로 나눈 몫만 반환합니다. 나머지가 있으면 마지막 페이지가 집계에서 빠지므로 다음 속성 기반 테스트가 실패합니다.

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

시드가 0이면 `blood test`는 535행에서 발견한 오류를 단 1행으로도 재현할 수 있음을 보여 줍니다. 출력된 `--replay` 명령을 실행하면 `assertion_failed: 0 < 1`이 표시됩니다. 한 행을 담으려면 한 페이지가 필요한데 `page_count(1)`은 0을 반환하기 때문입니다.

### 두 요청 중 먼저 도착한 응답 사용하기

`race`는 두 모의 요청 중 먼저 도착한 응답을 선택합니다. 이어서 다른 요청을 취소하고 해당 작업이 종료될 때까지 기다린 뒤 결과를 반환합니다.

```rust
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

## 내장 라이브러리

Blood는 네이티브 UI, 데이터베이스, 네트워크, 데이터 형식, 압축 등을 위한 자체 라이브러리를 제공합니다. 모두 컴파일러와 같은 저장소에 있습니다.

### 네이티브 앱

`ui` 라이브러리는 GPU로 네이티브 창을 그립니다. 컨트롤, 레이아웃, 텍스트, 애니메이션 기능이 들어 있습니다.

<img src="docs/assets/ui.png" alt="스위치 네 개, 진행률 표시줄, Publish 버튼이 있는 릴리스 체크리스트 앱" width="400">

다음 코드는 스위치와 버튼을 그리고 클릭을 처리합니다. [전체 앱 코드](pkg/ui/examples/checklist.blood)는 59줄입니다.

```rust
v.col("card", ui.Box { style: card }) { mut v =>
    for i in 0..4u64 {
        if i > 0 { ui.kit.divider_h(mut v, "d${i}", .Dark) }
        ui.kit.switch(mut v, ITEMS[i], ITEMS[i], s.done[i], .Toggle(i), .Dark)
    }
}
ui.kit.button(mut v, "publish", label, btn, .Dark, .Publish)
```

```rust
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}
```

앱을 실행하려면 다음 명령을 사용하세요.

```sh
git clone https://github.com/anomalyco/blood && cd blood
blood run ui.checklist.main
```

macOS에서 `ui`를 사용하려면 Xcode Command Line Tools 16.3 이상이 필요합니다. Linux에서는 Clang 19 이상, Vulkan 드라이버, `/usr/local`에 설치된 `wgpu-native` v29가 필요합니다. Wayland, XCB, xkbcommon, FreeType, HarfBuzz, Fontconfig의 개발 패키지도 있어야 합니다. 브라우저 앱에는 별도의 [`ui.web`](pkg/ui/web/) 패키지를 사용합니다.

### SQL

`sql`은 쿼리 결과의 각 행을 구조체에 매핑합니다. 이 예제에서는 Blood로 작성한 SQLite 구현체인 `bsqlite`를 사용합니다. 예제를 프로젝트에서 실행하려면 [`sql`과 `sql.sqlite` 패키지를 추가하세요](docs/guide/packages.md). PostgreSQL 클라이언트도 제공됩니다.

```rust
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, std.sys.Random.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

### HTTP와 JSON

`@derive(http.Api)`는 하나의 서비스 정의에서 라우터와 클라이언트를 생성합니다. 다음 테스트에서는 소켓을 열지 않고 API를 호출합니다. 이 예제에는 `http` 패키지가 필요합니다.

```rust
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer Users.Live: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { Users.Live, Users.Http.App, http.Call.Loopback } {
        assert Users.Http.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```

### 더 많은 라이브러리

| 분야 | 패키지 |
|---|---|
| 앱과 터미널 | [`ui`](pkg/ui/), [`tui`](pkg/tui/), [`terminal`](pkg/terminal/), [`vt`](pkg/vt/), [`motion`](pkg/motion/) |
| 데이터베이스 | [`sql`](pkg/sql/), [`bsqlite`](pkg/bsqlite/), [`pg`](pkg/pg/), [`redis`](pkg/redis/), [`kv`](pkg/kv/) |
| 네트워크와 모니터링 | [`http`](pkg/http/), [`grpc`](pkg/grpc/), [`jsonrpc`](pkg/jsonrpc/), [`otel`](pkg/otel/), [`metrics`](pkg/metrics/) |
| 암호 기술과 TLS | [`crypto`](pkg/crypto/), [`crypto.awslc`](pkg/crypto/awslc/), [`tls`](pkg/tls/), [`tls.awslc`](pkg/tls/awslc/), [`jwt`](pkg/jwt/) |
| 데이터 형식 | [`toml`](pkg/toml/), [`yaml`](pkg/yaml/), [`csv`](pkg/csv/), [`cbor`](pkg/cbor/), [`msgpack`](pkg/msgpack/), [`proto`](pkg/proto/), [`md`](pkg/md/) |
| 압축과 아카이브 | [`std.compress`](std/compress/) (deflate, gzip, zstd), [`lz4`](pkg/lz4/), [`xz`](pkg/xz/), [`snappy`](pkg/snappy/), [`zip`](pkg/zip/), [`tar`](pkg/tar/) |
| 텍스트 | [`regex`](pkg/regex/), [`diff`](pkg/diff/), [`fuzzy`](pkg/fuzzy/), [`syntax`](pkg/syntax/) |
| 이미지, 오디오, 수학 | [`image`](pkg/image/), [`audio`](pkg/audio/), [`color`](pkg/color/), [`math`](pkg/math/) |

### 도구

`blood` 명령으로 코드를 빌드, 검사, 린트, 테스트, 벤치마크, 프로파일링할 수 있습니다. 패키지 관리 기능과 언어 서버도 제공합니다. [지원하는 에디터](editors/README.md)는 VS Code, Zed, Neovim, Sublime Text입니다.

## 암호 기술과 TLS

Blood에는 기본으로 선택되는 암호 라이브러리나 TLS 라이브러리가 없습니다. `http`, `grpc`, `pg`, `redis`, `jwt` 같은 패키지가 요구하는 `crypto.Crypto` 또는 `tls.Tls`의 구현을 `main`에서 직접 지정하세요.

- **AWS-LC(운영 환경에 권장).** [`crypto.awslc`](pkg/crypto/awslc/)와 [`tls.awslc`](pkg/tls/awslc/)는 [AWS-LC](https://github.com/aws/aws-lc)와 Argon2 참조 구현을 감싸는 패키지입니다. BoringSSL에서 파생된 AWS-LC는 보안 감사를 거쳤고 운영 환경에서도 검증되었습니다. 다만 Blood 팀이 새로 작성한 래퍼는 별도의 보안 감사를 받지 않았습니다. `package.blood`에서 `allow_ffi: true`를 설정하고 두 패키지를 추가하세요. Blood가 필요한 라이브러리를 자동으로 내려받아 단일 바이너리에 링크하므로 따로 설치할 필요는 없습니다.
- **순수 Blood 구현(개발 중, 보안 감사 전).** `crypto.Unaudited`와 `tls.Unaudited`는 C 코드 없이 Blood로만 작성한 구현체입니다. 아직 개발 중이며 보안 감사를 받지 않았으므로 테스트와 실험에만 사용하세요. `std.crypto`, BLAKE3, `bls`, `kzg`, `merkle`, `secp256k1`도 마찬가지입니다.
- **TLS 비활성화.** `tls.Disabled`는 TLS를 끄고 모든 TLS 연결을 거부합니다. 로컬에서 평문 `http://`로만 통신하거나 데이터베이스에 암호화 없이 연결하는 앱에 사용합니다.

```rust
provide { crypto.awslc.Sys, crypto.awslc.Live, tls.awslc.Sys, tls.awslc.Live } {
    // http, grpc, pg, redis and jwt all use AWS-LC here
}
```

## 저장소 구조

| 디렉터리 | 내용 |
|---|---|
| [`examples/`](examples/README.md) | 작은 프로그램 |
| [`apps/`](apps/) | [`bgrep`](apps/bgrep/), [`bfd`](apps/bfd/), [`bjq`](apps/bjq/) 등의 애플리케이션 |
| [`std/`](std/) | 표준 라이브러리 |
| [`pkg/`](pkg/) | 공식 패키지 |
| [`editors/`](editors/README.md) | VS Code, Zed, Neovim, Sublime Text용 에디터 설정 |
| [`compiler/`](compiler/) | 셀프 호스팅 컴파일러 |
| [`bench/wasm/`](bench/wasm/README.md) | WebAssembly 벤치마크 |
| [`skills/blood/`](skills/blood/SKILL.md) | 코딩 에이전트용 지침 |

## 이슈와 라이선스

버그 제보와 아이디어는 [이슈](https://github.com/anomalyco/blood/issues)에 남겨 주세요. 현재 외부 풀 리퀘스트는 받지 않습니다. 보안 문제는 [비공개로 제보](.github/SECURITY.md)해 주세요.

Blood는 [MIT 라이선스](LICENSE)를 따릅니다.
