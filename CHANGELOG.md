cookbook-drill CHANGELOG
===============

## 2.0.5

  - Miguel Negrón
    - [46b24f6] Merge pull request #16 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [58eb323] Add the cookbook dependencies and the installed packages to the SBOM

## 2.0.4

  - Miguel Negrón
    - [8316d20] Merge pull request #15 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [826d801] Update the pinned actions to their Node 24 versions

## 2.0.3

  - Miguel Negrón
    - [cc8de3f] Merge pull request #11 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [e50bd74] Pin the CI tools and restrict the workflow token

## 2.0.2

  - Miguel Negrón
    - [03091ba] Merge pull request #10 from redBorder/bugfix/rpm_release
  - manegron
    - [03091ba] Use the same RPM release as the other cookbooks

## 2.0.1

  - Miguel Negrón
    - [85ae707] Merge pull request #9 from redBorder/feature/sbom
  - manegron
    - [85ae707] Generate the SBOM and the vulnerability report of each release

## 2.0.0

  - Miguel Negrón
    - [d397840] Merge pull request #8 from redBorder/improvement/#27292_remove_consul
  - manegron
    - [d397840] Merge pull request #8 from redBorder/improvement/#27292_remove_consul
    - [fc30e72] Remove consul dependencies

## 1.0.0

  - Miguel Negrón
    - [455ae08] Merge pull request #6 from redBorder/improvement/#27293_minio_to_seaweed
  - manegron
    - [455ae08] Merge pull request #6 from redBorder/improvement/#27293_minio_to_seaweed
    - [1f1445f] Swap minio by seaweed

## 0.0.4

  - manegron
    - [8cb808a] Upload cookbook only if opscode-erchef is active

## 0.0.3

  - Pablo Pérez
    - [621ae65] Bugfix/#24059 fix file and historical buttons not working (#4)

## 0.0.2

  - Juan Soto
    - [070289e] Change type of 'noext' format from text to json in drill storage configuration
    - [c0e1425] Remove outdated comment regarding Java configuration in drill environment script
    - [4ac4ddc] Fix syntax by adding a missing comma in drill configuration

## 0.0.1

  - Juan Soto
    - [db1bdf9] Change node attribute from override to normal for drill registration status
    - [b934967] Add directory cleanup in remove action and update port in register action
    - [55fedc2] Remove ipaddress attribute from config resource
