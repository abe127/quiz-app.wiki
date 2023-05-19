※「かかった時間」はM2 Macで計測した時間です。

# DockerでAngularの環境構築をする

## 必要なファイルを作成する

### Dockerfileを作成

`./Dockerfile`を作成し、以下のコードをコピペする。

```dockerfile
FROM node:18-bullseye-slim

WORKDIR /projects

RUN npm install -g @angular/cli
```

nodeのバージョンは適宜設定する。
* [Angularのバージョン](https://angular.io/guide/versions)
* [Dockerでサポートされているnodeのバージョン](https://hub.docker.com/_/node)

Angularのバージョンを指定する必要がある場合、`@angular/cli`にバージョンを指定すること。

```dockerfile
RUN npm install -g @angular/cli@15
```

### docker-compose.ymlを作成

`./docker-compose.yml`を作成し、以下のコードをコピペする。

```yaml
version: '3'

services:
  angular:
    build: .
    ports:
      - "4200:4200"
    volumes:
      - ".:/projects"
    tty: true
```

コンテナ内部に入ってプロジェクト作成をするのでこれだけでOK。

### ここまでのディレクトリ構成

```
.
├── docker-compose.yml
└── Dockerfile
```

## Docker imageの作成とコンテナ起動

以下のコマンドを実行する。

```Shell
$ docker compose up
```

imageが作成されコンテナが起動する。

かかった時間: 1分しないくらい

<details><summary>完了後のターミナル</summary>

```Shell
abe@abehikarinoMacBook-Pro-6 quiz-app % docker-compose up
Creating network "quiz-app_default" with the default driver
Building angular
[+] Building 22.1s (7/7) FINISHED                                                                                                                                                           
 => [internal] load build definition from Dockerfile                                                                                                                                   0.0s
 => => transferring dockerfile: 121B                                                                                                                                                   0.0s
 => [internal] load .dockerignore                                                                                                                                                      0.0s
 => => transferring context: 2B                                                                                                                                                        0.0s
 => [internal] load metadata for docker.io/library/node:18-bullseye-slim                                                                                                               2.9s
 => [1/3] FROM docker.io/library/node:18-bullseye-slim@sha256:2ff9841de879f1a2d2d8ef83183c2d93435c451a36d6cfb37b3331d1386c00f8                                                         5.1s
 => => resolve docker.io/library/node:18-bullseye-slim@sha256:2ff9841de879f1a2d2d8ef83183c2d93435c451a36d6cfb37b3331d1386c00f8                                                         0.0s
 => => sha256:5205d3c96e34e3502feffbd6168561b5931a7c5608fdddd97db6f05b7d20ffc0 1.37kB / 1.37kB                                                                                         0.0s
 => => sha256:ffcf491b44d591e11bccd348f049bbbcd6253acacce1ed8baadc7d8d149a36cb 6.86kB / 6.86kB                                                                                         0.0s
 => => sha256:b5d25b35c1dbfa256bea3dd164b2048d6c7f8074a555213c493c36f07bf4c559 30.05MB / 30.05MB                                                                                       1.6s
 => => sha256:16e6eb86fc3b48885be78bcca13157227dec1049ef069f65497294a50c8a3b87 4.18kB / 4.18kB                                                                                         0.6s
 => => sha256:a256ca9e9d58b55aeed97686cf85a2957acae4ed308f0aed6497ed488526d5db 46.07MB / 46.07MB                                                                                       1.6s
 => => sha256:2ff9841de879f1a2d2d8ef83183c2d93435c451a36d6cfb37b3331d1386c00f8 1.21kB / 1.21kB                                                                                         0.0s
 => => sha256:da17e5aa54d02c86d18a94e4d773db76ebf26c28dae77eeaa1378f4bc18429ec 2.76MB / 2.76MB                                                                                         1.1s
 => => sha256:7fc3c85f502e073694199fc2273c3e1719e8c9aad4c51d23e2e94466aa0b261c 451B / 451B                                                                                             1.3s
 => => extracting sha256:b5d25b35c1dbfa256bea3dd164b2048d6c7f8074a555213c493c36f07bf4c559                                                                                              1.2s
 => => extracting sha256:16e6eb86fc3b48885be78bcca13157227dec1049ef069f65497294a50c8a3b87                                                                                              0.0s
 => => extracting sha256:a256ca9e9d58b55aeed97686cf85a2957acae4ed308f0aed6497ed488526d5db                                                                                              1.6s
 => => extracting sha256:da17e5aa54d02c86d18a94e4d773db76ebf26c28dae77eeaa1378f4bc18429ec                                                                                              0.1s
 => => extracting sha256:7fc3c85f502e073694199fc2273c3e1719e8c9aad4c51d23e2e94466aa0b261c                                                                                              0.0s
 => [2/3] WORKDIR /projects                                                                                                                                                            0.7s
 => [3/3] RUN npm install -g @angular/cli                                                                                                                                             12.6s
 => exporting to image                                                                                                                                                                 0.6s
 => => exporting layers                                                                                                                                                                0.6s
 => => writing image sha256:a54b063f13e3bfafd640bd80231d64debbd8a388c125c2a7261904525aa68605                                                                                           0.0s
 => => naming to docker.io/library/quiz-app_angular                                                                                                                                    0.0s

Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them
WARNING: Image for service angular was built because it did not already exist. To rebuild this image you must use `docker-compose build` or `docker-compose up --build`.
Creating quiz-app_angular_1 ... done
Attaching to quiz-app_angular_1
angular_1  | Welcome to Node.js v18.16.0.
angular_1  | Type ".help" for more information.
```

</details>

## Angularプロジェクトの作成

まずはコンテナに入る。

コンテナは起動したまま、別のターミナルを立ち上げて以下のコマンドを実行する。

```Shell
$ docker compose exec angular bash 
```

コマンドを実行するとコンテナ内に入ることができる。

<details><summary>コンテナに入れたターミナル</summary>

```Shell
abe@abehikarinoMacBook-Pro-6 quiz-app % docker-compose exec angular bash 
root@bd74276fdb32:/projects# 
```

</details>

念のため以下のコマンドでAngularのバージョンを確認してみる。

```Shell
$ ng version
```

<details><summary>Angularのバージョンが確認できたターミナル</summary>

```Shell
root@bd74276fdb32:/projects# ng version

     _                      _                 ____ _     ___
    / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
   / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
  / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
 /_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
                |___/
    

Angular CLI: 16.0.2
Node: 18.16.0
Package Manager: npm 9.5.1
OS: linux arm64

Angular: 
... 

Package                      Version
------------------------------------------------------
@angular-devkit/architect    0.1600.2 (cli-only)
@angular-devkit/core         16.0.2 (cli-only)
@angular-devkit/schematics   16.0.2 (cli-only)
@schematics/angular          16.0.2 (cli-only)
```

</details>

コンテナ内に入った状態でAngularプロジェクトを作成する。

```Shell
$ ng new angular-app
```

Angularチームにプロジェクトの情報を送るか聞かれる。

そのまま **Enter** でデフォルトのNoを選択。

```Shell
$ root@bd74276fdb32:/projects# ng new angular-app
? Would you like to share pseudonymous usage data about this project with the 
Angular Team
at Google under Google's Privacy Policy at https://policies.google.com/privacy.
 For more
details and how to change this setting, see https://angular.io/analytics. (y/N)
```

routingを追加するか聞かれる。

最初からあった方が便利なので **yを入力しEnter**

```Shell
? Would you like to add Angular routing? (y/N)
```

スタイルシートは何を使うか聞かれる。

SCSSを使いたいので **矢印キーで選択してEnter**

```Shell
? Which stylesheet format would you like to use? 
  CSS 
❯ SCSS   [ https://sass-lang.com/documentation/syntax#scss                ] 
  Sass   [ https://sass-lang.com/documentation/syntax#the-indented-syntax ] 
  Less   [ http://lesscss.org                                             ] 
```

パッケージのインストールが開始する。

かかった時間: 5分くらい

<details><summary>完了後のターミナル</summary>

```Shell
root@bd74276fdb32:/projects# ng new angular-app
? Would you like to share pseudonymous usage data about this project with the 
Angular Team
at Google under Google’s Privacy Policy at https://policies.google.com/privacy.
 For more
details and how to change this setting, see https://angular.io/analytics. No
Global setting: disabled
Local setting: No local workspace configuration file.
Effective status: disabled
? Would you like to add Angular routing? Yes
? Which stylesheet format would you like to use? SCSS   [ 
https://sass-lang.com/documentation/syntax#scss                ]
CREATE angular-app/README.md (1064 bytes)
CREATE angular-app/.editorconfig (274 bytes)
CREATE angular-app/.gitignore (548 bytes)
CREATE angular-app/angular.json (2899 bytes)
CREATE angular-app/package.json (1042 bytes)
CREATE angular-app/tsconfig.json (901 bytes)
CREATE angular-app/tsconfig.app.json (263 bytes)
CREATE angular-app/tsconfig.spec.json (273 bytes)
CREATE angular-app/.vscode/extensions.json (130 bytes)
CREATE angular-app/.vscode/launch.json (470 bytes)
CREATE angular-app/.vscode/tasks.json (938 bytes)
CREATE angular-app/src/main.ts (214 bytes)
CREATE angular-app/src/favicon.ico (948 bytes)
CREATE angular-app/src/index.html (296 bytes)
CREATE angular-app/src/styles.scss (80 bytes)
CREATE angular-app/src/app/app-routing.module.ts (245 bytes)
CREATE angular-app/src/app/app.module.ts (393 bytes)
CREATE angular-app/src/app/app.component.scss (0 bytes)
CREATE angular-app/src/app/app.component.html (23115 bytes)
CREATE angular-app/src/app/app.component.spec.ts (1006 bytes)
CREATE angular-app/src/app/app.component.ts (216 bytes)
CREATE angular-app/src/assets/.gitkeep (0 bytes)
✔ Packages installed successfully.
```

</details>

## Agnularを起動する

コンテナを起動し、コンテナ内に入った状態で以下のコマンドを実行し、Angularを起動する。

かかった時間: 1分くらい

```Shell
$ cd angular-app
$ ng serve --host 0.0.0.0
```
※Docker上でAngularを起動する場合は`--host 0.0.0.0`をつけないとコンテナ外から見れないので注意

<details><summary>Angularが起動できたターミナル</summary>

```Shell
root@bd74276fdb32:/projects/angular-app# ng serve --host 0.0.0.0

Warning: This is a simple server for use in testing or debugging Angular applications
locally. It hasn't been reviewed for security issues.

Binding this server to an open connection can result in compromising your application or
computer. Using a different host than the one passed to the "--host" flag might result in
websocket connection issues. You might need to use "--disable-host-check" if that's the
case.
    
✔ Browser application bundle generation complete.

Initial Chunk Files   | Names         |  Raw Size
vendor.js             | vendor        |   2.26 MB | 
polyfills.js          | polyfills     | 328.94 kB | 
styles.css, styles.js | styles        | 226.83 kB | 
main.js               | main          |  48.11 kB | 
runtime.js            | runtime       |   6.52 kB | 

                      | Initial Total |   2.86 MB

Build at: 2023-05-19T06:44:40.256Z - Hash: aec4e4bfa2a60169 - Time: 7234ms

** Angular Live Development Server is listening on 0.0.0.0:4200, open your browser on http://localhost:4200/ **


✔ Compiled successfully.
```

</details>

http://localhost:4200/ にアクセスし、Angularアプリが見れることを確認する。

# 開発するときに使うコマンド

### Dockerコンテナを起動する

```Shell
$ docker compose up
```

Docker Desktopが起動していないとコンテナの起動に失敗するので注意。

Mac再起動後にDocker Desktopの起動を忘れてコンテナ起動に失敗するのはあるある。

### コンテナに入る

```Shell
$ docker compose exec {サービス名} bash
```

`{サービス名}`には`docker-compose.yml`で指定したサービス名が入る。

[DockerでAngularの環境構築をする](#DockerでAngularの環境構築をする)で作成した`docker-compose.yml`の場合、`{サービス名}`は`angular`となる。

### コンテナから出る

コンテナに入っている状態で以下のコマンドを実行する。

```Shell
$ exit
```

コンテナに入っていない状態で叩くとそのターミナルが終了する。

### コンテナを停止する

コンテナを起動しているターミナル上で `Ctrl+C`

### パッケージをインストールする

```Shell
$ npm install
```

Angularアプリのディレクトリ直下で実行すること。

### Angularを起動する

コンテナ内で以下のコマンドを実行する。

```Shell
$ ng serve --host 0.0.0.0
```

Angularアプリのディレクトリにいないと失敗するので注意。

### Angularを停止する

Angularを起動しているターミナル上で `Ctrl+C`

# コンテナ起動と同時にAngularを起動する

[DockerでAngularの環境構築をする](#DockerでAngularの環境構築をする)ではコンテナの起動とAngularの起動を別々に行っていたが、同時に起動することができる。

`Dockerfile`を以下のように書き換える。

バージョンを書き換えている場合は注意。

```dockerfile
FROM node:18-bullseye-slim

WORKDIR /projects/angular-app

RUN npm install -g @angular/cli
```

`docker-compose.yml`を以下のように書き換える。

```yml
version: "3"

services:
  angular:
    build: .
    ports:
      - "4200:4200"
    volumes:
      - "./angular-app:/projects/angular-app"
    tty: true
    entrypoint:
      - sh
    command:
      - -c
      - |
        npm install
        ng serve --host 0.0.0.0 --disable-host-check
```

imageの再構築とコンテナ作成、起動までを以下のコマンドで実行する。

```Shell
$ docker compose up --build
```

コンテナ起動後にAngularが起動されればOK。

これ以降は`docker compose up`コマンドで同時起動ができる。