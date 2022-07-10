## version

```yaml
version: 1
```

lscbuildのYAMLフォーマットのバージョンを指定します。  
2022/07/01現在、 `1` のみ対応しています。

## jobs

```yaml
jobs:
  foo:
    # job object
  bar:
    # job object
```

ジョブを定義します。  
配下のオブジェクトのキーをジョブの名前として扱います。

## job.steps

```yaml
jobs:
  foo:
    steps:
      - cmd: n lts
      - cmd: yarn install
      - cmd: yarn test
      - cmd: yarn build
　　　　- cmd: aws s3 sync ./dist/ s3://hoge-bucket/
```

ジョブ中に実行する操作を配列で指定します。

## job.steps[].name

```yaml
jobs:
  foo:
    steps:
      - name: list files
        cmd: ls -la
```

ジョブ中に実行する操作の名前を指定します。  
未指定の場合は、 `job.steps[].cmd` をログに出力します。

## job.steps[].cmd

```yaml
jobs:
  foo:
    steps:
      - cmd: ls -la
```

ジョブ中に実行するコマンドを指定します。

## job.steps[].dir

```yaml
jobs:
  foo:
    steps:
      - cmd: ls -la
        dir: /usr/local
```

ジョブ中に実行するコマンドの作業ディレクトリを指定します。

## job.steps[].env

## job.steps[].if

### job.steps[].if[].directory.exists

### job.steps[].if[].directory.missing

### job.steps[].if[].file.exists

### job.steps[].if[].file.missing

## job.shell

## job.env