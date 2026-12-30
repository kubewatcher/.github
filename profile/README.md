# KubeWatcher

An AI watchman for Kubernetes. It watches your clusters, investigates failures
and prepares fixes that wait for your approval.

[![Watch the 48 second demo](https://kubewatcher.com/demo/kubewatcher-demo.webp)](https://www.youtube.com/watch?v=IHtpF74duNo)

## How it works

1. A small agent in your cluster detects failures such as OOMKilled, CrashLoopBackOff and ImagePullBackOff.
2. KubeWatcher investigates with read-only tools and explains the cause, citing its evidence.
3. You see the exact change and approve, edit or reject it.
4. The agent applies the signed fix, checks it worked, and keeps a snapshot so you can roll back.

The agent starts in read-only mode and only connects out, over mutual TLS.

## Open source agent

The code that runs in your cluster is public: [kubewatcher/cluster-agent](https://github.com/kubewatcher/cluster-agent) (Apache-2.0).

## Links

[Website](https://kubewatcher.com) · [Docs](https://kubewatcher.com/docs) · [Install guide](https://kubewatcher.com/docs/install) · [Pricing](https://kubewatcher.com/pricing)
