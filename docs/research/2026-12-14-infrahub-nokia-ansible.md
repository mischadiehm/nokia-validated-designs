# Should Infrahub manage service assignments on the Nokia fabric?

Decision brief · 14 December 2026 · Proposed experiment on the three-stage EVPN-VXLAN design

## TL;DR

**Try one service withdrawal and restoration with Infrahub Community and our existing Ansible stack.** An operator should be able to open server `s3`, see the evidence for its connection to leaf4, withdraw its network access and review exactly what Ansible will remove. The cable stays connected throughout. Nokia EDA provides an independent way to check the expected behavior.

**The strongest potential benefit is a shared, reviewable answer to three questions.** Where is this server connected? Which service should it receive? Did the approved change actually take effect? Today Git describes the intended switch configuration. A running switch supplies evidence about its neighbors. The deployment and traffic checks supply the outcome. Infrahub could connect those records for a reviewer who does not work in SR Linux configuration every day.

**The business case is still open.** Our Ansible design already deploys and validates the fabric. For a single team comfortable reviewing Git, a second platform adds work. Infrahub earns its cost if it eliminates recurring investigation or handoffs between server and network teams. We have evidence for the mechanisms and a way to measure that benefit. We have no measured time savings or error reduction yet.

### How much each benefit weighs

These proposed weights reflect the consequences of getting a change wrong. The first two benefits carry 70% because a correct change depends on identifying the right port and withdrawing access completely. The pilot would measure the actual return.

| Weight | Benefit and why it matters | Evidence and what to measure |
| ---: | --- | --- |
| **35%** | **Identify the endpoint and show uncertainty.** A wrong port can interrupt another customer's service. | SR Linux reports LLDP identities when neighbors advertise them. Count confirmed, unknown and incorrect matches. Compare time to identify the port with today's workflow. [Nokia LLDP fields](https://documentation.nokia.com/srlinux/22-11/SR_Linux_Book_Files/interfaces/lldp.html) |
| **35%** | **Review one service decision and its exact consequences.** A stale membership can leave access active even after a request is closed. | Leaf4 expresses the attachment in two places. Infrahub can show a data diff and a generated artifact together. Ask a reviewer to predict both removals and identify any unrelated changes. [Leaf4 intent][leaf4] · [Infrahub review](https://docs.infrahub.app/proposed-changes/overview) |
| **20%** | **Connect approval to the live result.** An operator needs to know whether a merged request reached the device. | The existing traffic matrix gives a precise prediction for this change. Record the applied revision, port state and named flow results beside the request. That reporting link requires integration work. [Traffic matrix][flows] |
| **10%** | **Coordinate shared resources across teams.** Address conflicts become expensive when several people build in parallel. | The Tucson exercise assigned distinct prefixes to parallel requests and reused an allocation on retry. Our fixed-address lab gives this little weight. Revisit if overlapping allocation requests occur. [C2, PDF p. 17](https://steinzi.com/autocon6-workshops/files/c2-infrahub-avd-slides.pdf#page=17) |

## The decision

**Classification — Two-way door.** This is a design for an isolated, reversible experiment. A live run or change to shared infrastructure requires separate operator authorization.

**Problem —** An engineer can deploy the known fabric, but a service reviewer must correlate inventory, physical evidence, two configuration entries and test results to establish who has access.

**Desired outcome —** One reviewed service decision changes only the verified attachment, and the requester can tell whether the change succeeded.

**Options —** The ICE score multiplies impact, confidence and ease on a 1–10 scale. The scores rank approaches to that outcome. They are independent of the benefit weights above.

| Approach | Impact | Confidence | Ease | ICE |
| --- | --- | --- | --- | ---: |
| Continue with Git and Ansible | 4 — delivers the service while leaving correlation to the reviewer | 9 — the [recorded lab run][record] and checked-in inventory establish the baseline | 10 — already available | 360 |
| Add one Infrahub assignment and a native transform | 9 — tests identity, review and delivery together | 7 — both endpoints of the handoff exist, but the new mapping and identity coverage need a lab run | 6 — one leaf and service limit the scope, with collection, mapping and result reporting to build | **378** |
| Introduce Alembic and multiple inventories now | 6 — adds portability with little immediate benefit to this request | 5 — adapters exist, while the Nokia output and cross-system ownership remain untested | 3 — adds an intermediate model, identity mappings and another runtime | 90 |

**Recommendation —** Pilot one real request with a service requester and a network reviewer. The close ranking of the first two options reflects uncertainty about day-to-day value. Use the [expansion criteria](#what-would-justify-expanding-it) to decide whether a second service is worth supporting.

## What the operator would do

Use the existing [two-spine, six-leaf, nine-endpoint fabric][design]. A service assignment means permission for an endpoint to use a network on a particular interface. The operator changes one field, from **active** to **withdrawn**, then restores it. The following is the proposed UI content for a confirmed attachment.

| Field | Example on the service record | Source |
| --- | --- | --- |
| Endpoint | `s3 / eth1` | Server inventory or confirmed operator record |
| Connection | `leaf4 / ethernet-1/3`, evidence source and time | Network observation or verified cabling record |
| Requested service | `macvrf-v20`, untagged | Approved assignment in Infrahub |
| Port and service policy | Port enabled, subinterface index `4096`, gateway `172.16.20.254`, VNI `10020` | Existing [host][leaf4] and [leaf defaults][leaves] in Git |
| Outcome | Reviewed revision, Ansible run, device result, traffic result | Ansible reporting back to the request |

The physical link stays up. The server keeps `172.16.20.3/24` and its routes. The service remains available on the fabric. Only this port's participation changes. The switch receives untagged traffic from the server. The number `4096` identifies a local SR Linux subinterface. It is a design convention, unrelated to the service number 20. [Endpoint settings][s3] · [Reference CLI][cli]

## Getting the initial records right

**An existing network starts with what we can establish.** Ansible knows how to reach leaf4. Its desired configuration identifies a service on port 3. Neither fact identifies the server at the far end. A model that silently assumes `s3` would make every later preview look more certain than the evidence allows.

1. **Seed known facts.** Load a minimal Infrahub schema, then import device names, management addresses and roles from [Ansible inventory][inventory]. Record intended service assignments from the resolved configuration. A one-time object-file load or API import is sufficient. The integrator owns the initial import. Operators subsequently edit records on branches. [Infrahub object loading](https://docs.infrahub.app/objects/create-objects)
2. **Observe the fabric.** A read-only Ansible step uses `nokia.srlinux.get` to collect interface state and LLDP neighbors. The existing [validation role][validate-role] demonstrates state reads. Adding neighbor collection and matching is new work. Store the local port, remote identifiers, evidence source and timestamp separately from desired service membership.
3. **Resolve identity.** Match fresh chassis and port IDs to a trusted endpoint record. A learned MAC can suggest a candidate behind a bridge. A silent server can leave the far end unknown. Report ambiguous, stale or conflicting evidence and require a verified port before targeting the endpoint. An observed move never authorizes a service move.
4. **Score discovery independently.** Withhold the [Containerlab links][cable] during discovery. Compare the findings against them afterward. If `s3` is silent, record that miss and enter an operator-confirmed binding for the service exercise. Count it as manual evidence. This lets the team evaluate service automation even when discovery is incomplete.

OpsMill's reference design starts with a planned fabric. Its server seed supplies a rack and a template. A generator chooses the intended connections. For existing networks OpsMill documents Sync imports from inventory or discovery systems. In this experiment Ansible supplies the observations directly. [Server seed](https://github.com/opsmill/infrahub-arista-avd/blob/698e522906844bd5ae63af65344f62c063aa191e/objects/single-dc-l3ls/60_servers.yml) · [Infrahub Sync](https://docs.infrahub.app/sync/sync/)

## How one service decision reaches SR Linux

```mermaid
flowchart TD
    A["Ansible inventory and read-only observations"] --> B["Infrahub endpoint and verified port"]
    B --> C["Operator requests active or withdrawn"]
    C --> D["Infrahub transform produces leaf4 intent"]
    D --> E["Review the record and exact changes"]
    E --> F["Ansible fetches the approved artifact"]
    G["Git supplies device and role defaults"] --> F
    F --> H["Narrowin role applies changes via Nokia modules"]
    H --> I["Check membership and traffic"]
    I --> J["Report the applied revision and result"]
```

**Keep the static Ansible inventory for this pilot.** It already assigns `leaf4` to `srl` and `leaves`. The lab recursively combines common, role and host settings into `srl_config`. Dynamic inventory could later supply the same hosts and groups if several systems need one device roster. It solves a separate problem. [Current merge][merge] · [Dynamic inventory plugin](https://docs.infrahub.app/ansible/guides/dynamic-inventory)

**Maintain the rule beside the three-stage design. Run it on an Infrahub worker.** A GraphQL query retrieves the confirmed port, service and requested state. A Python transform returns a per-device JSON artifact. This puts the generated intent in the proposed change where the operator can review it. The Ansible artifact module returns JSON as a dictionary. The reusable SR Linux collection continues to accept its existing input. [Native transforms](https://docs.infrahub.app/transformations/overview) · [Artifact retrieval](https://docs.infrahub.app/ansible/references/plugins/artifact_fetch_module)

For **active**, the entire contribution to leaf4's host intent is shown below in the repository's YAML notation. It reproduces the [two existing entries][leaf4]. Git owns the physical interface, LLDP, shared MAC-VRF, IRB and VXLAN policy.

```yaml
srl_host:
  update:
    interface:
      ethernet-1/3:
        subinterface:
          '4096':
            type: bridged
            admin-state: enable
            vlan:
              encap: untagged
    network-instance:
      macvrf-v20:
        interface:
          ethernet-1/3.4096: {}
```

For **withdrawn**, retain the assignment record and its verified target. Generate scoped deletes for the membership and the dedicated subinterface only after confirming ownership. A missing record, empty query or failed fetch stops the run. Treating lost input as a request to disconnect a server would make a data outage a network outage. [Narrowin retirement semantics][retire]

**Three integration details determine whether the result is trustworthy.**

- **One owner per field.** Compare the generated active fragment with the resolved baseline first. In the pilot's execution path, exclude exactly those two Git-owned entries before merging the generated contribution. Keep the original Git inventory as the independent baseline. A full redeploy must respect the same ownership or it could silently restore withdrawn access.
- **Deploy what was reviewed.** An artifact ID can persist while the content changes. Bind the review to the artifact content digest and Git revision. Compare them before applying the candidate diff. If they diverge, regenerate and review. [Infrahub artifact behavior](https://docs.infrahub.app/artifacts/overview)
- **Keep approval and execution distinct.** Record the last successfully verified assignment and the Ansible outcome. After a failed run, inspect actual state before retrying. Retire completed delete instructions before the port can be reused. The existing collection applies a transaction per device. [Configuration role][config-role]

## What EDA already does and how to verify the prototype

Nokia Event-Driven Automation (EDA) already implements the service rule. On leaf4, its `Interface` carries `eda.nokia.com/untagged-v20: enabled`. The `untagged-v20` VLAN selects that label and attaches the port to `macvrf-v20`. Removing and restoring the label gives us an independent expression of the same operator decision. EDA also supplies fabric generation, transaction previews and coordinated rollback on supported devices. The proposed pilot covers one attachment on one leaf. [Interface label][eda-port] · [VLAN selector][eda-vlan] · [Fabric resource][eda-fabric] · [EDA transactions](https://docs.eda.dev/26.4/tour-of-eda/transactions/)

**Use EDA as a separate comparison run.** Both variants cable `s3:eth1` to leaf4 port 3 and use the same gateway. The checked-in EDA topology pins SR Linux 24.10.2, while the Ansible topology pins 26.7.2. Compare service membership, reachability and the affected devices. Literal configuration text can vary. Run the variants separately because they share management addresses. The external-node EDA example requires a suitable EDA installation and license. The free playground is useful for exploring the workflow. [EDA topology][eda-topo] · [EDA endpoint][eda-server] · [EDA prerequisites][eda-readme] · [Try EDA](https://docs.eda.dev/latest/getting-started/try-eda/)

### The result we should see

**These are predictions.** Three of the ten existing test flows involve `s3`. Inspect the named outcomes because any three failures would give the same aggregate count. The normal validation playbook expects every configured ping to succeed, so its success criterion applies at baseline and after restoration. [Traffic matrix][flows] · [Validation playbook][validation]

| Stage | Expected evidence |
| --- | --- |
| Baseline | Generated active intent gives identical release-matched operations to the Git baseline. No device diff. All ten flows pass. |
| Withdraw | Leaf4 loses only the service-owned membership and subinterface. Physical port stays up. The shared gateway and VNI remain. Exactly `s1-to-s3-v10-v20`, `s3-to-s6-v20-v30` and `s3-to-s5-lo` lose reachability. The other seven flows pass. |
| Repeat | Reapplying the same request produces zero device changes. Read back the membership to confirm it remains absent. |
| Restore | Membership and reachability return. All ten flows and the ordinary validation playbook pass. A second application reports zero changes. |

The [lab record][record] documents a historical 10/10 baseline. The [design README][design] also reports successful runs on two releases despite its older render-only banner. Re-establish that baseline before attributing any failures to the experiment. No Infrahub pilot, discovery run or EDA comparison has been executed for this brief.

## What would justify expanding it

Have the same operator and reviewer perform the request through Git and through Infrahub. Record time to identify the target, independent edits, handoffs, review time, errors and any manual cleanup. Count the work behind the UI, including stale identity resolution and transform maintenance. Estimate monthly hours saved from request frequency times the observed time difference, then subtract recurring platform and mapping work.

**Expand only if the technical checks pass and a recurring task becomes measurably easier.** If discovery is weak but assigned ports are trustworthy, limit requests to verified ports. If the only gain is a second device list, retain Git and Ansible. A single successful demo establishes feasibility. Repeated requests establish value.

### When Alembic becomes relevant

Veit Heller's Alembic becomes interesting when a second environment uses NetBox or Nautobot and the same service request must survive different object models. Define a shared service record then map each system's identifiers and relationships into it. Choose one authoritative writer per field. For one-way imports into Infrahub, check its existing [Sync adapters](https://docs.infrahub.app/sync/sync/) first.

Alembic's open core provides Infrahub, NetBox and Nautobot adapters and a typed mapping engine. Its map operation emits Alembic inventory. We would still own the Nokia rule and the output conversion. The project describes its operations layer as commercial. The first pilot needs only Infrahub Community, the OpsMill Ansible plugin and the existing Nokia automation. [Alembic scope](https://github.com/cyberwitchery/alembic/tree/9572c1d0d7aaca9f43a14c4ac59117b7da72fa62) · [Mapping specification](https://github.com/cyberwitchery/alembic/blob/9572c1d0d7aaca9f43a14c4ac59117b7da72fa62/docs/map.md) · [Infrahub editions](https://opsmill.com/pricing/)

### What the Tucson workshops established

The C2 rack exercise showed one request generating new leaves and changes to both existing spines. Its combined lab ended at artifact download. Live testing belonged to the separate AVD exercise. D2 assigns service rules and acceptance criteria to the implementing team and calls for a single authority per field. Those findings support reviewing generated changes and carefully defining ownership. They leave Nokia discovery, delivery and savings for the pilot to prove. The fixed-port experiment here supersedes the earlier collapsed-spine VLAN 50 suggestion. [C2 rack change, pp. 42–43](https://steinzi.com/autocon6-workshops/files/c2-infrahub-avd-slides.pdf#page=42) · [C2 endpoint, p. 48](https://steinzi.com/autocon6-workshops/files/c2-infrahub-avd-slides.pdf#page=48) · [D2 responsibilities, p. 56](https://steinzi.com/autocon6-workshops/files/d2-slides.pdf#page=56) · [D2 ownership, p. 67](https://steinzi.com/autocon6-workshops/files/d2-slides.pdf#page=67) · [Conference report, slides, speakers and repository map](2026-12-14-infrahub-arista-avd.md)

[leaf4]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/ansible/host_vars/leaf4.yml
[flows]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/network-tests/3-stage-with-ansible.yml
[record]: ../validation/2026-06-10-ansible-lab-validation.md
[design]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/README.md
[leaves]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/ansible/group_vars/leaves/srl_config.yml
[s3]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/ansible/host_vars/s3.yml
[cli]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-without-eda/configs/leaf4.cli
[inventory]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/ansible/inventory.yml
[validate-role]: ../../../narrowin-srlinux-intent-collection/roles/srl_validate/tasks/main.yml
[cable]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/3-stage-with-ansible.clab.yaml
[merge]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/ansible/group_vars/srl/srl_config.yml
[retire]: ../../../narrowin-srlinux-intent-collection/examples/brownfield/README.md
[config-role]: ../../../narrowin-srlinux-intent-collection/roles/srl_config/tasks/main.yml
[eda-port]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/interfaces.yaml
[eda-vlan]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/virtual-networks.yaml
[eda-fabric]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/fabric.yaml
[eda-topo]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/3-stage-with-eda.clab.yaml
[eda-server]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/base-configs/s3.sh
[eda-readme]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-eda/README.md
[validation]: ../../validated-designs/3-stage-evpn-vxlan/3-stage-evpn-vxlan-clab-with-ansible/playbooks/validate.yml
