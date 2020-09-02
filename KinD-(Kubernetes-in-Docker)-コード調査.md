kind create cluster実行時の内部処理
==================================
pkg/cluster/provider.go
```
131 // Create provisions and starts a kubernetes-in-docker cluster
132 // TODO: move name to an option to override config
133 func (p *Provider) Create(name string, options ...CreateOption) error {
134         // apply options
135         opts := &internalcreate.ClusterOptions{
136                 NameOverride: name,
137         }
138         for _, o := range options {
139                 if err := o.apply(opts); err != nil {
140                         return err
141                 }
142         }
143         return internalcreate.Cluster(p.logger, p.provider, opts)
144 }
```

pkg/cluster/internal/create/create.go
```
 74 // Cluster creates a cluster
 75 func Cluster(logger log.Logger, p providers.Provider, opts *ClusterOptions) error {
 [..]
124         if !opts.StopBeforeSettingUpKubernetes {
125                 actionsToRun = append(actionsToRun,
126                         kubeadminit.NewAction(), // run kubeadm init
127                 )
128                 // this step might be skipped, but is next after init
129                 if !opts.Config.Networking.DisableDefaultCNI {
130                         actionsToRun = append(actionsToRun,
131                                 installcni.NewAction(), // install CNI
132                         )
133                 }
134                 // add remaining steps
135                 actionsToRun = append(actionsToRun,
136                         installstorage.NewAction(),                // install StorageClass
137                         kubeadmjoin.NewAction(),                   // run kubeadm join
138                         waitforready.NewAction(opts.WaitForReady), // wait for cluster readiness
139                 )
140         }
[..]
142         // run all actions
143         actionsContext := actions.NewActionContext(logger, status, p, opts.Config)
144         for _, action := range actionsToRun {
145                 if err := action.Execute(actionsContext); err != nil {
146                         if !opts.Retain {
147                                 _ = delete.Cluster(logger, p, opts.Config.Name, opts.KubeconfigPath)
148                         }
149                         return err
150                 }
151         }
```

下記のように kubeadm init を実行
pkg/cluster/internal/create/actions/kubeadminit/init.go
```
 41 // Execute runs the action
 42 func (a *action) Execute(ctx *actions.ActionContext) error {
 [..]
 59         // run kubeadm
 60         cmd := node.Command(
 61                 // init because this is the control plane node
 62                 "kubeadm", "init",
 63                 // skip preflight checks, as these have undesirable side effects
 64                 // and don't tell us much. requires kubeadm 1.13+
 65                 "--skip-phases=preflight",
 66                 // specify our generated config file
 67                 "--config=/kind/kubeadm.conf",
 68                 "--skip-token-print",
 69                 // increase verbosity for debugging
 70                 "--v=6",
 71         )
```