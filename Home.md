Welcome to the github-actions-continuous-delivery-azure wiki!

- [GitHub Actionsのワークフロー構文](https://docs.github.com/ja/actions/reference/workflow-syntax-for-github-actions#)
- [ワークフローをトリガーするイベント](https://docs.github.com/ja/actions/reference/events-that-trigger-workflows#webhook-events)

## Step1

```yml
on: 
  pull_request:
    types: [labeled]
```

[ワークフローをトリガーするイベント](https://docs.github.com/ja/actions/reference/events-that-trigger-workflows#webhook-events)を参照。