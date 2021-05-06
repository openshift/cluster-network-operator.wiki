override-cno-control-patch.yaml
`- op: add`
  `path: /spec/overrides`
  `value: []`
`- op: add`
  `path: /spec/overrides/-`
  `value:`
    `kind: Deployment`
    `name: network-operator`
    `group: operator.openshift.io`
    `namespace: openshift-network-operator`
    `unmanaged: true# sets network operator deployment unmanaged from clusterversion`

$ oc patch --type=json -p "$(cat override-cno-control-patch.yaml)" clusterversion version


