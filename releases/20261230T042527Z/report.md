# Threat intelligence report 20261230T042527Z

Published by WatchmanHQ (https://watchmanhq.com). Free, best effort, provided as is, with no warranty of any kind. Check every entry against your own traffic before you block it. Terms: https://watchmanhq.com/terms/ Wrong entry? https://watchmanhq.com/false-positives/ . License: CC BY 4.0; credit WatchmanHQ when you share it.

Generated 2026-12-30 04:25 UTC. **Valid until 2027-01-02 04:25 UTC**; do not enforce these lists after that.

| Confident (validated) | Blocking candidates | Hunting only | Compromise check (in hunting) | Enrichment only |
|---|---|---|---|---|
| 181 | 6051 | 7851 | 458 | 8848 |

## Block now

Passed every safety check and validation (see METHODOLOGY.md), and either reported as malicious by at least 2 independent sources (corroborated), or reported in the last 30 days with a stated malicious role and registered by the attacker shortly before, with nothing archived under its name earlier (attacker-registered). These are in `confident/`. Impact on your own network is not assessed here: check your traffic first.

| Indicator | Role | Publishers | First reported | What it is | Block scope | Why confident |
|---|---|---|---|---|---|---|
| `132[.]243[.]175[.]158` | c2 | 7: Arctic Wolf, Check Point Research, Cisco Talos, Darktrace, Elastic Security Labs, Huntress, Sophos Threat Research | 2026-12-09 | registered 2026-08-12 (118 days before the report), network: ALEXHOST SRL | exact ip | corroborated |
| `45[.]39[.]198[.]18` | payload delivery | 5: Cisco Talos, Darktrace, Elastic Security Labs, Huntress, Securelist | 2026-12-10 | registered 2025-01-07 (701 days before the report), network: Internet Utilities NA LLC | exact ip | corroborated |
| `149[.]104[.]111[.]71` | payload delivery | 4: Darktrace, Elastic Security Labs, Huntress, Zscaler ThreatLabz | 2026-12-10 | registered 2023-08-04 (1223 days before the report), network: KaopuCloud-TW | exact ip | corroborated |
| `180[.]71[.]194[.]241` | listed ioc | 4: Arctic Wolf, Darktrace, Elastic Security Labs, Huntress | 2026-12-09 | network: IP Manager | exact ip | corroborated |
| `38[.]33[.]137[.]165` | c2 | 4: Darktrace, Rapid7, ReversingLabs, Zscaler ThreatLabz | 2026-12-09 | registered 2024-02-20 (1022 days before the report), network: PEG TECH INC | exact ip | corroborated |
| `182[.]255[.]88[.]100` | listed ioc | 3: Cisco Talos, Darktrace, Elastic Security Labs | 2026-12-10 | registered 2024-07-08 (884 days before the report), network: R5G NETWORK OPERATIONS PTY LTD administrator | exact ip | corroborated |
| `130[.]12[.]182[.]25` | listed ioc | 3: Cisco Talos, Darktrace, Elastic Security Labs | 2026-12-10 | registered 2025-10-08 (427 days before the report), network: Netiface LLC | exact ip | corroborated |
| `162[.]35[.]108[.]23` | listed ioc | 3: Cisco Talos, Darktrace, Elastic Security Labs | 2026-12-10 | registered 2026-08-06 (125 days before the report), network: Interserver, Inc | exact ip | corroborated |
| `td-pool-01[.]f1push-eino[.]workers[.]dev` | c2 | 3: Arctic Wolf, Darktrace, Huntress | 2026-12-09 | not established | exact host | corroborated |
| `134[.]255[.]225[.]217` | listed ioc | 3: Arctic Wolf, Darktrace, Huntress | 2026-12-09 | registered 2012-04-24 (5342 days before the report), network: IWERK-MNT | exact ip | corroborated |
| `f004643fe2538eae4051661e0a567498d46c81c934bf0e0a8ea2ed454e39cc41` | malware file | 3: Arctic Wolf, Darktrace, Zscaler ThreatLabz | 2026-12-09 | not established | file hash | corroborated |
| `cdn007-digitaldownloads[.]com` | c2 | 3: BleepingComputer, Huntress, Microsoft Threat Intelligence | 2026-11-11 | registered 2026-03-06 (250 days before the report) | domain and subdomains | corroborated |
| `sc[.]payproofkit[.]com` | c2 | 3: BleepingComputer, Huntress, Microsoft Threat Intelligence | 2026-11-11 | registered 2026-09-07 (65 days before the report) | exact host | corroborated |
| `918fa52ae45ed60ba7cc8bdc99c3cbe9ab92e0375ec31fc05d0d4513be11c593` | malware file | 3: Microsoft Threat Intelligence, ReversingLabs, Zscaler ThreatLabz | 2026-07-31 | not established | file hash | corroborated |
| `be99857449d2856dd5a84e21c8a3d5e0e01456adb44062ddec5a6b4970d8d42c` | malware file | 3: Microsoft Threat Intelligence, ReversingLabs, Zscaler ThreatLabz | 2026-07-31 | not established | file hash | corroborated |
| `617b67a8e1210e4fc87c92d1d1da45a2f311c08d26e89b12307cf583c900d101` | malware file | 3: Elastic Security Labs, Microsoft Threat Intelligence, NVISO Labs | 2026-03-31 | not established | file hash | corroborated |
| `92ff08773995ebc8d55ec4b8e1a225d0d1e51efa4ef88b8849d0071230c9645a` | malware file | 3: Elastic Security Labs, Microsoft Threat Intelligence, NVISO Labs | 2026-03-31 | not established | file hash | corroborated |
| `fcb81618bb15edfdedfb638b4c08a2af9cac9ecfa551af135a8402bf980375cf` | malware file | 3: Elastic Security Labs, Microsoft Threat Intelligence, NVISO Labs | 2026-03-31 | not established | file hash | corroborated |
| `79b3b8b1760bb33a4040d6c4c7d23937492cc8805c0ed0d65bd0e942ebfe633d` | malware file | 2: Huntress, Seqrite | 2026-12-10 | not established | file hash | corroborated |
| `113[.]20[.]3[.]196` | listed ioc | 2: Darktrace, Datadog Security Labs | 2026-12-10 | registered 2024-07-08 (884 days before the report), network: R5G NETWORK OPERATIONS PTY LTD administrator | exact ip | corroborated |
| `130[.]94[.]109[.]54` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2025-09-29 (436 days before the report), network: LIGHT NODE LIMITED | exact ip | corroborated |
| `177[.]231[.]251[.]14` | listed ioc | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2013-02-20 (5040 days before the report), network: Mega Cable, S.A. de C.V. | exact ip | corroborated |
| `179[.]43[.]175[.]22` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2013-11-12 (4775 days before the report), network: PRIVATE LAYER INC | exact ip | corroborated |
| `198[.]200[.]58[.]21` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2013-02-12 (5048 days before the report), network: PEG TECH INC | exact ip | corroborated |
| `203[.]91[.]76[.]102` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2020-10-08 (2253 days before the report), network: LANLIAN INTERNATIONAL HOLDING GROUP LIMITED | exact ip | corroborated |
| `91[.]92[.]43[.]233` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2025-07-17 (510 days before the report), network: DEDIKIO-MNT | exact ip | corroborated |
| `241e5259ce7f12e1b92d8cd6c60496ddd027bbb089955830415a561a1bb1119f` | malware file | 2: Arctic Wolf, Check Point Research | 2026-12-09 | not established | file hash | corroborated |
| `2d21e9a8eb5c3ce00c1e24486c2553aedc05797c79b63dd7be259a5f1aa063ef` | malware file | 2: Check Point Research, Cisco Talos | 2026-12-10 | not established | file hash | corroborated |
| `7ae476e5512cfc5a1b8e43047ffd4e9d04b0e5d4ba80db5e1c0f3c99f655ebfe` | malware file | 2: Check Point Research, Huntress | 2026-12-10 | not established | file hash | corroborated |
| `b67e9477a0abebe0d9eafdb295c6f085dd8f003f368c138e5529f9e3e728ec6a` | malware file | 2: Cisco Talos, Darktrace | 2026-12-10 | not established | file hash | corroborated |
| `85[.]215[.]172[.]215` | payload delivery | 2: Darktrace, Silent Push | 2026-12-10 | registered 2024-11-21 (748 days before the report), network: AS8560-MNT | exact ip | corroborated |
| `hxxp://91[.]108[.]240[.]156:3000/app.js` | payload delivery | 2: Socket, Unit 42 | 2026-11-09 | network: aeza-mnt | exact url | corroborated |
| `177[.]104[.]169[.]18` | listed ioc | 2: Darktrace, Microsoft Threat Intelligence | 2026-12-10 | registered 2011-10-27 (5522 days before the report), network: EVEO S.A. | exact ip | corroborated |
| `3915ffe2f8f9bf922b3c2932bc36567d3502eb3d4ea39c6227ebb178715e5647` | malware file | 2: Darktrace, Microsoft Threat Intelligence | 2026-12-10 | not established | file hash | corroborated |
| `recorde[.]nameresolve[.]online` | listed ioc | 2: Darktrace, Datadog Security Labs | 2026-12-10 | registered 2026-09-05 (95 days before the report) | exact host | corroborated |
| `107[.]149[.]188[.]45` | listed ioc | 2: Darktrace, Datadog Security Labs | 2026-12-10 | registered 2013-11-08 (4779 days before the report), network: PEG TECH INC | exact ip | corroborated |
| `196[.]251[.]102[.]210` | listed ioc | 2: Darktrace, Datadog Security Labs | 2026-12-10 | registered 2026-12-23, network: Qazi Sikandar Raza | exact ip | corroborated |
| `localaiphotoshop[.]com` | payload delivery | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2026-12-08 (1 days before the report), archived since 2026-12-09 | domain and subdomains | corroborated, attacker-registered |
| `144[.]208[.]127[.]163` | listed ioc | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2016-05-18 (3857 days before the report), network: Shock Hosting LLC | exact ip | corroborated |
| `172[.]105[.]169[.]125` | payload delivery | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2022-12-21 (1449 days before the report), network: Linode | exact ip | corroborated |
| `2[.]57[.]122[.]129` | listed ioc | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2019-03-21 (2820 days before the report), network: ABUSE DEP | exact ip | corroborated |
| `69[.]48[.]229[.]90` | listed ioc | 2: Darktrace, Elastic Security Labs | 2026-12-10 | registered 2026-02-09 (303 days before the report), network: BL Networks | exact ip | corroborated |
| `hxxp://132[.]243[.]175[.]158:8008/FinalNimAgent.exe` | payload delivery | 2: Elastic Security Labs, Huntress | 2026-12-10 | network: ALEXHOST SRL | exact url | corroborated |
| `hxxp://182[.]255[.]88[.]100/install-1.bat` | payload delivery | 2: Cisco Talos, Elastic Security Labs | 2026-12-10 | network: R5G NETWORK OPERATIONS PTY LTD administrator | exact url | corroborated |
| `129[.]226[.]91[.]205` | listed ioc | 2: Darktrace, Huntress | 2026-12-10 | registered 2018-03-26 (3180 days before the report), network: ACEVILLE PTE.LTD. | exact ip | corroborated |
| `149[.]56[.]17[.]168` | listed ioc | 2: Darktrace, Huntress | 2026-12-10 | registered 2016-07-29 (3785 days before the report), network: OVH Hosting, Inc. | exact ip | corroborated |
| `38[.]242[.]137[.]130` | listed ioc | 2: Darktrace, Huntress | 2026-12-10 | registered 1991-04-16 (13021 days before the report), network: Cogent Communications, LLC | exact ip | corroborated |
| `59[.]96[.]60[.]100` | listed ioc | 2: Darktrace, Huntress | 2026-12-10 | registered 2019-06-29 (2720 days before the report), network: BSNL Hostmaster | exact ip | corroborated |
| `hxxp://180[.]71[.]194[.]241:4999/s` | payload delivery | 2: Arctic Wolf, Huntress | 2026-12-09 | network: IP Manager | exact url | corroborated |
| `113[.]44[.]130[.]39` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2008-10-15 (6629 days before the report), network: Liu Liqun | exact ip | corroborated |
| `114[.]66[.]36[.]40` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2014-10-29 (4424 days before the report), network: Deng Wei | exact ip | corroborated |
| `115[.]231[.]176[.]128` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2014-10-20 (4433 days before the report), network: li yuan | exact ip | corroborated |
| `120[.]199[.]9[.]131` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2008-09-04 (6670 days before the report), network: China Mobile Communications Group Co., Ltd | exact ip | corroborated |
| `149[.]104[.]83[.]63` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2023-05-30 (1289 days before the report), network: Lightnode-VN | exact ip | corroborated |
| `154[.]66[.]106[.]155` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2014-09-08 (4475 days before the report), network: Nelson Lopes | exact ip | corroborated |
| `189[.]105[.]65[.]64` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2026-09-03 (97 days before the report), network: HGC-ASIA-MNT | exact ip | corroborated |
| `200[.]125[.]32[.]10` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2004-05-11 (8247 days before the report), network: Administracion Nacional de Telecomunicaciones | exact ip | corroborated |
| `39[.]109[.]109[.]18` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2026-08-07 (124 days before the report), network: TENGSHENG TECH LIMITED | exact ip | corroborated |
| `47[.]97[.]197[.]89` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2015-02-27 (4303 days before the report), network: Li Jia | exact ip | corroborated |
| `70[.]34[.]206[.]199` | listed ioc | 2: Cisco Talos, Darktrace | 2026-12-10 | registered 2021-07-19 (1969 days before the report), network: Vultr | exact ip | corroborated |
| `186[.]190[.]215[.]154` | listed ioc | 2: Arctic Wolf, Darktrace | 2026-12-09 | registered 2024-04-30 (953 days before the report), network: GTHost | exact ip | corroborated |
| `211[.]167[.]38[.]218` | listed ioc | 2: Arctic Wolf, Darktrace | 2026-12-09 | registered 2008-09-04 (6670 days before the report), network: Yongchao Ding | exact ip | corroborated |
| `211[.]167[.]38[.]226` | listed ioc | 2: Arctic Wolf, Darktrace | 2026-12-09 | registered 2008-09-04 (6670 days before the report), network: Yongchao Ding | exact ip | corroborated |
| `67[.]220[.]7[.]79` | listed ioc | 2: Darktrace, Rapid7 | 2026-12-09 | registered 2008-01-03 (6914 days before the report), network: US Internet Corp | exact ip | corroborated |
| `802d0178d4577b71094561bf590cb682c0fb4fcb8d5797e6ad4c2ade4f23edb9` | malware file | 2: Arctic Wolf, Darktrace | 2026-12-09 | not established | file hash | corroborated |
| `ecb58cb29078d9646ad1dcdbe51526f2d9cfea06be5fb2ab183e8ecc3ab6bf15` | malware file | 2: K7 Labs, Microsoft Threat Intelligence | 2026-10-31 | not established | file hash | corroborated |
| `eil786npto9u5bq[.]icu` | payload delivery | 2: Censys, Zscaler ThreatLabz | 2026-11-17 | registered 2026-11-16 (1 days before the report) | domain and subdomains | corroborated |
| `f7b84b9a94f749f8ced3f0112d0a66894e8bbc3b4aa5592021d1b8976a9bad40` | malware file | 2: Censys, ReversingLabs | 2026-11-17 | not established | file hash | corroborated |
| `21f28e8517a10ffe431f8d68f5875c85eca4001ae6d118322b0a41873998eb5e` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `325e7e9f0ec94e41ad1a1b7a3f18a6b8b5bffece2e2b97b8d3369eb967452f93` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `39fa329f2a93f734b0bb8f5adb203ea3331d1ae479832a5015a54cb17aabd663` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `3d20a8bc91351a9a16b6db243b848ceca0206b7a8623b02d2af553a9c9f7e0a9` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `54d885b7d7161c9ed96489c66364c4bfbf635929166843bba10d97d46b5a2e1f` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `c275ccbe520ef3c0f02dc6a35389e427f9f1b4e0b12e140cd7bf7179ce143f02` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `d27fa34414e6201d5e03e559ef634f020057554d7b3f4898dd5d7cd3e989e110` | malware file | 2: Elastic Security Labs, Socket | 2026-11-17 | not established | file hash | corroborated |
| `ns[.]mo7sen[.]dev` | c2 | 2: Huntress, Microsoft Threat Intelligence | 2026-11-11 | registered 2026-04-23 (201 days before the report) | exact host | corroborated |
| `3c7a98f0fdb6235b8076319c74dc1085f7b349b6d750416dd0cadb07d7972ec4` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `43b7a5e56f9e6c7b74e1ce2b7b5af63f383084625fcc2d3a5985fa1059e2db95` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `454c43d296b1276bde9a4f6ff1da2221cb35ccdb2fc7991bdd572e45bce12a8a` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `4a1dd3cd2ea14368afadf7e9dfdd63b104e3981ef8c85bbb6510919b810af04b` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `50659748723e906c8b3d3c0386bd4cf692f693a3e23639398c1a14d0c31fed61` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `5dd3a6ba806ac472663e243cfc1c034c534d5d9a42ec362c3dbf0f8d950148d0` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `7a9aca9fdd4dcc13fe497cabdb13ca1e5d6a529271c8aa495e5ca1c1c80271ec` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `81cc2baa35b798d6084bd078662fa29ff28df02c46c6ccdb2b43bde97d19f781` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `8cb5f48bbe70b5248db7f327f3d1ad6649df5c767d2a7e0711ee147fd92e06af` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `94b93c649b0ae0281352da9d01761fa9195ab1e6ac7010af3b9ba1646355eb11` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `b93f10f30ee453d1e1c046fec9d141c41d7680be5cd46c3aeb3febe0f4953b4d` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `cf50d73fa8117a758093b1344de41cd6a6ccddc645cdda1fa91a9264efe93956` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `d2ed7a7bf4f8ac9c7969e9b3a07ebd4dda0d858f372c876ac0a041611698de9a` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-11-12 | not established | file hash | corroborated |
| `dobeqnesmot[.]cc` | listed ioc | 2: Check Point Research, Symantec Threat Intelligence | 2026-10-15 | registered 2026-08-30 (45 days before the report) | domain and subdomains | corroborated |
| `hjazfioe[.]surf` | listed ioc | 2: Check Point Research, Symantec Threat Intelligence | 2026-10-15 | registered 2026-09-01 (43 days before the report) | domain and subdomains | corroborated |
| `neihite[.]cc` | listed ioc | 2: Check Point Research, Symantec Threat Intelligence | 2026-10-15 | registered 2026-08-08 (67 days before the report) | domain and subdomains | corroborated |
| `www[.]litellm[.]dev` | phishing | 2: Datadog Security Labs, Socket | 2026-10-21 | registered 2026-10-13 (7 days before the report) | exact host | corroborated |
| `6bbf10bcbef7ac5102b54c81137859891a3802dbacd888be90f990d50e18b0b4` | malware file | 2: Lab52, Symantec Threat Intelligence | 2026-06-16 | not established | file hash | corroborated |
| `fc96a04c615847f0fb1391f04d9d1aac7f78ddfb7d459168df0a4172b98354e2` | malware file | 2: Huntress, Microsoft Threat Intelligence | 2026-09-09 | not established | file hash | corroborated |
| `4fff28eecc0ab6303e4948df77671009dda5b93ed3d1cead527b02d1317426bc` | malware file | 2: Group-IB, Infoblox Threat Intel | 2026-04-10 | not established | file hash | corroborated |
| `1d09357b6a096fdc35cd5c873eed15665d6b3c879d20c8cf01e6bca0005512cf` | malware file | 2: Symantec Threat Intelligence, Zscaler ThreatLabz | 2026-06-09 | not established | file hash | corroborated |
| `2cd88d5280a61714836f5f07a16df190911c5b952af2998dbbcda910b3b1c494` | malware file | 2: Symantec Threat Intelligence, Zscaler ThreatLabz | 2026-06-09 | not established | file hash | corroborated |
| `9e52cc90cff150abe21f0a6440e86e0a99ff383b81061b96def8948e21d0ac66` | malware file | 2: Symantec Threat Intelligence, Zscaler ThreatLabz | 2026-06-09 | not established | file hash | corroborated |
| `ced6b0f44410f6133ad63b61e04613a8b56cc3338d7b34497540e9541163e7ec` | malware file | 2: Symantec Threat Intelligence, Zscaler ThreatLabz | 2026-06-09 | not established | file hash | corroborated |
| `2d91a78e739891c9854c254f5b2a6b84c0e167dfa253466cbccd2cdd1c20145d` | malware file | 2: Sophos Threat Research, Symantec Threat Intelligence | 2026-07-09 | not established | file hash | corroborated |
| `54dc7ea54a1317cca0e890a2770630cf7fa6c97813e0cb9d2caa93012b350668` | malware file | 2: Elastic Security Labs, Microsoft Threat Intelligence | 2026-08-04 | not established | file hash | corroborated |
| `9fc2570b7cef51c1b8df116d144d11ff4096357be7d2c4c6367cfc2509cf1bcc` | malware file | 2: Elastic Security Labs, Microsoft Threat Intelligence | 2026-08-04 | not established | file hash | corroborated |
| `fd3ca4007b225fdf8de7af4345a19179d5efa8c4bb9205f88cda806e5684b1eb` | malware file | 2: Elastic Security Labs, Microsoft Threat Intelligence | 2026-08-04 | not established | file hash | corroborated |
| `8e07beb854f77e90c174829bd4e01e86779d596710ad161dbc0e02a219d6227f` | malware file | 2: Microsoft Threat Intelligence, Sekoia | 2025-12-15 | not established | file hash | corroborated |
| `22b38dad7da097ea03aa28d0614164cd25fafeb1383dbc15047e34c8050f6f67` | malware file | 2: Check Point Research, Microsoft Threat Intelligence | 2026-04-20 | not established | file hash | corroborated |
| `fe1033335a045c696c900d435119d210361966e2fb5cd1ba3382608cfa2c8e68` | malware file | 2: Check Point Research, Microsoft Threat Intelligence | 2026-04-20 | not established | file hash | corroborated |
| `0db36a04d304ad96f9e6f97b531934594cd95a5cea9ff2c9af249201089dc864` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `332ba2f0297dfb1599adecc3e9067893e7cf243aa23aedce4906a4c480574c17` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `38bd137c672bd58d08c4f0502f993a6561e2c3411773d1ae57ee0151a0a9d11d` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `43dc62cef52ebdd69e79f10015b3e13890f26c058325c0ff139c70f8d8eadcfa` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `44f4f7aca7f1d9bfdaf7b3736934cbe19f851a707662f8f0b0c49b383e054250` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `74882085db2088356ed7f72f01e0404a0a98cda88ef56fb15ce74c1f36b26d27` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `8808c794c24367438f183e4be941876f1d3ecd0c8d2eb43b10d2380841d2283b` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `9cf029daca89523d917dafed0568d11d00e45ec96b5b90b4a1f7fd4018c7da84` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `9e4a658e6d831c9e9bdfe11884a75b7c64812ed0a80e8495ddf6b316505acac1` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `b19e06da580cf91691eda066ac9ee4b09c6e5dc26c367af12660fe1f9306eec4` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `bc3b44154518c5794ce639108e7b9c5fecb0c189607a26de1aaed518d890c7ad` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `d4a7e9f107fe40c1a5d0139c6c6e25bf6bf57f61feff090bee28f476bb3cc3c2` | malware file | 2: Check Point Research, Unit 42 | 2026-05-22 | not established | file hash | corroborated |
| `05eac3663d47a29da0d32f67e10d161f831138e10958dcd88b9dc97038948f69` | malware file | 2: Check Point Research, Unit 42 | 2026-01-13 | not established | file hash | corroborated |
| `ed8560c1ac7ceb6983ba995124d5917dc1a00288912387a6389296637d5f815c` | malware file | 2: Microsoft Threat Intelligence, NVISO Labs | 2026-04-01 | not established | file hash | corroborated |
| `f7d335205b8d7b20208fb3ef93ee6dc817905dc3ae0c10a0b164f4e7d07121cd` | malware file | 2: Microsoft Threat Intelligence, NVISO Labs | 2026-03-31 | not established | file hash | corroborated |
| `6f079c1e2655ed391fb8f0b6bfafa126acf905732b5554f38a9d32d0b9ca407d` | malware file | 2: Seqrite, Unit 42 | 2025-12-22 | not established | file hash | corroborated |
| `4ec3c90846af6b79ee1a5188eefa3fd21f6d4cf6` | malware file | 2: ESET WeLiveSecurity, Elastic Security Labs | 2026-01-23 | not established | file hash | corroborated |
| `proxy2[.]plexmex1bcd[.]tech` | c2 | 2: ANY.RUN, Darktrace | 2026-12-10 | registered 2026-12-09 (0 days before the report) | exact host | attacker-registered |
| `rbxroblox[.]net` | c2 | 2: BleepingComputer, Check Point Research | 2026-12-04 | registered 2026-09-13 (81 days before the report), archived since 2026-09-13 | domain and subdomains | attacker-registered |
| `40616[.]xyz` | payload delivery | 1: Elastic Security Labs | 2026-12-28 | registered 2026-08-01 (149 days before the report) | domain and subdomains | attacker-registered |
| `m2mf5ley1t[.]com` | payload delivery | 1: Elastic Security Labs | 2026-12-28 | registered 2026-08-17 (133 days before the report) | domain and subdomains | attacker-registered |
| `sfqt6[.]com` | payload delivery | 1: Socket | 2026-12-23 | registered 2026-11-12 (41 days before the report) | domain and subdomains | attacker-registered |
| `carriers-access[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-11-12 (40 days before the report), archived since 2026-11-12 | domain and subdomains | attacker-registered |
| `eurotransportportal[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-11-06 (46 days before the report), archived since 2026-11-06 | domain and subdomains | attacker-registered |
| `google[.]registrations-logistic[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-11-05 (47 days before the report) | exact host | attacker-registered |
| `google[.]registrations-logistics[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-10-30 (53 days before the report) | exact host | attacker-registered |
| `logistics-carriers[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-11-09 (43 days before the report), archived since 2026-11-09 | domain and subdomains | attacker-registered |
| `outlook[.]registrations-logistics[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-10-30 (53 days before the report) | exact host | attacker-registered |
| `registrations-logistic[.]com` | phishing | 1: Cyble | 2026-12-23 | registered 2026-11-05 (47 days before the report), archived since 2026-11-05 | domain and subdomains | attacker-registered |
| `hxxps://cargo-portal-europe[.]com/cargo-portal.apk` | payload delivery | 1: Cyble | 2026-12-23 | registered 2026-11-23 (29 days before the report), archived since 2026-11-23 | exact url | attacker-registered |
| `artex[.]lol` | c2 | 1: Proofpoint Threat Insight | 2026-12-21 | registered 2026-10-13 (69 days before the report), archived since 2026-10-14 | domain and subdomains | attacker-registered |
| `cdnbox7258[.]com` | c2 | 1: Elastic Security Labs | 2026-12-18 | registered 2026-12-01 (17 days before the report), archived since 2026-12-07 | domain and subdomains | attacker-registered |
| `addressproxy2[.]plexmex1bcd[.]tech` | c2 | 1: ANY.RUN | 2026-12-17 | registered 2026-12-09 (7 days before the report) | exact host | attacker-registered |
| `plexmex1bcd[.]tech` | c2 | 1: ANY.RUN | 2026-12-17 | registered 2026-12-09 (7 days before the report), archived since 2026-12-09 | domain and subdomains | attacker-registered |
| `test[.]plexmex1bcd[.]tech` | c2 | 1: ANY.RUN | 2026-12-17 | registered 2026-12-09 (7 days before the report) | exact host | attacker-registered |
| `bitrefill[.]com-gift-cards-busd[.]com` | phishing | 1: Silent Push | 2026-12-14 | registered 2026-11-26 (18 days before the report) | exact host | attacker-registered |
| `bitreflll[.]com-gift-cards-ape2[.]com` | phishing | 1: Silent Push | 2026-12-14 | registered 2026-12-05 (9 days before the report) | exact host | attacker-registered |
| `play-google-poznajmy[.]com` | payload delivery | 1: Silent Push | 2026-12-14 | registered 2026-11-28 (16 days before the report), archived since 2026-11-29 | domain and subdomains | attacker-registered |
| `global-route-hub[.]com` | c2 | 1: Socket | 2026-12-14 | registered 2026-09-22 (83 days before the report), archived since 2026-09-22 | domain and subdomains | attacker-registered |
| `kyantos[.]com` | c2 | 1: Socket | 2026-12-14 | registered 2026-11-09 (35 days before the report), archived since 2026-11-09 | domain and subdomains | attacker-registered |
| `nexocra[.]com` | c2 | 1: Socket | 2026-12-14 | registered 2026-11-09 (35 days before the report), archived since 2026-11-09 | domain and subdomains | attacker-registered |
| `partbela[.]com` | c2 | 1: Socket | 2026-12-14 | registered 2026-12-07 (7 days before the report), archived since 2026-12-08 | domain and subdomains | attacker-registered |
| `vareltrix[.]com` | c2 | 1: Socket | 2026-12-14 | registered 2026-11-09 (35 days before the report), archived since 2026-11-09 | domain and subdomains | attacker-registered |
| `hxxps://api[.]vareltrix[.]com/api/` | c2 | 1: Socket | 2026-12-14 | registered 2026-11-09 (35 days before the report) | exact url | attacker-registered |
| `hxxps://api[.]zensatia[.]com/api/` | c2 | 1: Socket | 2026-12-14 | registered 2026-11-09 (35 days before the report) | exact url | attacker-registered |
| `arcadehearth[.]com` | payload delivery | 1: Silent Push | 2026-12-14 | registered 2026-08-15 (120 days before the report) | domain and subdomains | attacker-registered |
| `roomsranked[.]com` | payload delivery | 1: Silent Push | 2026-12-14 | registered 2026-09-14 (90 days before the report), archived since 2026-09-14 | domain and subdomains | attacker-registered |
| `x132v[.]com` | payload delivery | 1: Socket | 2026-12-11 | registered 2026-11-17 (24 days before the report), archived since 2026-11-18 | domain and subdomains | attacker-registered |
| `hxxps://localaiphotoshop[.]com/files/rns.exe` | payload delivery | 1: Elastic Security Labs | 2026-12-10 | registered 2026-12-08 (2 days before the report), archived since 2026-12-09 | exact url | attacker-registered |
| `blog[.]tibetanmonasteries[.]com` | c2 | 1: Volexity | 2026-12-10 | registered 2026-07-27 (136 days before the report) | exact host | attacker-registered |
| `file[.]tibetanmonasteries[.]com` | phishing | 1: Volexity | 2026-12-10 | registered 2026-07-27 (136 days before the report) | exact host | attacker-registered |
| `api[.]nvalt-manager[.]com` | c2 | 1: Fortinet Threat Research | 2026-12-10 | registered 2026-09-05 (95 days before the report) | exact host | attacker-registered |
| `www[.]mailgoogle[.]app` | phishing | 1: Fortinet Threat Research | 2026-12-10 | registered 2026-11-10 (30 days before the report), archived since 2026-11-10 | exact host | attacker-registered |
| `sergifdhs[.]com` | c2 | 1: Elastic Security Labs | 2026-12-10 | registered 2026-07-28 (134 days before the report) | domain and subdomains | attacker-registered |
| `file-installer[.]cc` | payload delivery | 1: BleepingComputer | 2026-12-07 | registered 2026-11-25 (12 days before the report), archived since 2026-11-25 | domain and subdomains | attacker-registered |
| `playgtaonpc[.]com` | payload delivery | 1: BleepingComputer | 2026-12-07 | registered 2026-11-25 (12 days before the report), archived since 2026-11-25 | domain and subdomains | attacker-registered |
| `multirbx[.]pro` | exfiltration | 1: Check Point Research | 2026-12-04 | registered 2026-08-12 (113 days before the report) | domain and subdomains | attacker-registered |
| `rbxmulti[.]guru` | payload delivery | 1: Check Point Research | 2026-12-04 | registered 2026-10-11 (54 days before the report), archived since 2026-10-11 | domain and subdomains | attacker-registered |
| `rbxnity[.]com` | payload delivery | 1: Check Point Research | 2026-12-04 | registered 2026-10-30 (34 days before the report), archived since 2026-10-30 | domain and subdomains | attacker-registered |
| `robloxmulti[.]pro` | payload delivery | 1: Check Point Research | 2026-12-04 | registered 2026-10-12 (52 days before the report), archived since 2026-10-12 | domain and subdomains | attacker-registered |
| `multirbx[.]foo` | exfiltration | 1: Check Point Research | 2026-12-04 | registered 2026-10-23 (41 days before the report), archived since 2026-10-24 | domain and subdomains | attacker-registered |
| `multirbxaccs[.]icu` | exfiltration | 1: Check Point Research | 2026-12-04 | registered 2026-06-14 (172 days before the report) | domain and subdomains | attacker-registered |
| `multirobls[.]net` | exfiltration | 1: Check Point Research | 2026-12-04 | registered 2026-09-29 (66 days before the report), archived since 2026-09-29 | domain and subdomains | attacker-registered |
| `robloxteammate[.]com` | c2 | 1: Check Point Research | 2026-12-04 | registered 2026-07-28 (128 days before the report), archived since 2026-09-10 | domain and subdomains | attacker-registered |
| `romulti[.]to` | phishing | 1: Check Point Research | 2026-12-04 | registered 2026-08-17 (108 days before the report), archived since 2026-09-10 | domain and subdomains | attacker-registered |
| `hxxps://api[.]rorun[.]org/v1/session` | c2 | 1: Check Point Research | 2026-12-04 | registered 2026-09-04 (90 days before the report) | exact url | attacker-registered |
| `pakcop[.]org` | payload delivery | 1: Group-IB | 2026-12-03 | registered 2026-06-05 (180 days before the report) | domain and subdomains | attacker-registered |
| `pakdigital[.]org` | c2 | 1: Group-IB | 2026-12-03 | registered 2026-10-23 (41 days before the report) | domain and subdomains | attacker-registered |
| `secscience[.]org` | c2 | 1: Group-IB | 2026-12-03 | registered 2026-07-31 (125 days before the report) | domain and subdomains | attacker-registered |
| `hxxps://pakcop[.]org/download/fetch/list1/22751/view/0c92310a-d9ae-4fea-8906-8b8760c9a596` | payload delivery | 1: Group-IB | 2026-12-03 | registered 2026-06-05 (180 days before the report) | exact url | attacker-registered |
| `support[.]serevantaitalio[.]pro` | payload delivery | 1: Jamf Threat Labs | 2026-12-02 | registered 2026-09-05 (88 days before the report) | exact host | attacker-registered |
| `pctrainerhub[.]com` | payload delivery | 1: ReversingLabs | 2026-12-02 | registered 2026-11-05 (27 days before the report), archived since 2026-11-05 | domain and subdomains | attacker-registered |
| `snekblockdev[.]com` | c2 | 1: ReversingLabs | 2026-12-02 | registered 2026-11-20 (12 days before the report), archived since 2026-11-21 | domain and subdomains | attacker-registered |
| `hxxps://horizonlauncher[.]net/install.ps1` | payload delivery | 1: ReversingLabs | 2026-12-02 | registered 2026-11-05 (26 days before the report), archived since 2026-11-05 | exact url | attacker-registered |

## Compromise check

458 reported domains and URLs are on domains already suspended or sinkholed, so blocking them does little. Search your DNS and proxy logs from the last 30 to 90 days for the names in `compromise-check/`. Never use it as a block list.

453 suspended by the registrar or registry, 5 sinkholed.

What a hit means depends on the role the report gave the entry (the `role` column of `lookup.csv`):

- 102 reported as phishing: someone opened the page and may have typed a password. Find the person behind the lookup, then sign them out everywhere, reset the password, and check sign-in methods, inbox rules, forwarding and connected apps. For a bank or payroll lure, check payees and direct-deposit details too.
- 96 reported as c2 (command and control), payload_delivery (malware download) or exfiltration (data theft): malware is probably on the device that made the lookup. Find that device and check it.
- 260 reported as listed_ioc (no role stated): it can be either. Check the device, and the account of the person who was using it.

## Validation

Every blocking candidate is checked before it is recommended: what the destination is, whether it existed long before the report (a compromised or repurposed site), whether it is shared infrastructure, whether a file is a known legitimate one, whether it is already suspended or sinkholed, and how current the evidence is. Only BLOCK_CANDIDATE indicators are in `blocking/` and `confident/`; the rest wait in `hunting/`, and TAKEN_DOWN ones are also in `compromise-check/`.

| Decision | Indicators |
|---|---|
| BLOCK_CANDIDATE | 6051 |
| REVIEW | 521 |
| TAKEN_DOWN | 458 |

Most common reasons: `NO_RECENT_REPORT` 5574, `EXPLICIT_ROLE` 5326, `NOT_A_KNOWN_FILE` 4411, `LISTED_WITHOUT_ROLE` 1704, `NEWLY_REGISTERED` 1179, `NO_HISTORY_BEFORE_REGISTRATION` 989, `DOMAIN_ON_HOLD` 457.

**Corroborated but held back:**

- `888317[.]xyz` TAKEN_DOWN: not assessed yet
- `1688360[.]cc` TAKEN_DOWN: not assessed yet
- `i[.]jiancai008[.]com` TAKEN_DOWN: not assessed yet
- `i[.]zhzy999[.]net` TAKEN_DOWN: not assessed yet
- `site[.]jiancai008[.]com` TAKEN_DOWN: not assessed yet
- `ssl[.]aaaaaaaa[.]cyou` REVIEW: listed without a stated role, but it has a long legitimate-looking history
- `near-copper-alligator[.]myfilebase[.]com` REVIEW: listed without a stated role, but it has a long legitimate-looking history
- `un[.]info[.]np` REVIEW: registration data unavailable: HTTP 404
- `186[.]240[.]199[.]73` REVIEW: network owner unavailable: HTTP 303
- `106[.]54[.]13[.]23` REVIEW: address operated by James Tian; shared by unrelated customers
- `58[.]87[.]96[.]44` REVIEW: address operated by James Tian; shared by unrelated customers
- `5vobauua3ojpklx[.]icu` TAKEN_DOWN: not assessed yet
- `bitget[.]bonto[.]io` REVIEW: registration data unavailable: HTTP 404
- `bonto[.]io` REVIEW: registration data unavailable: HTTP 404
- `coinbase[.]bonto[.]io` REVIEW: registration data unavailable: HTTP 404
- `exodus[.]bonto[.]io` REVIEW: registration data unavailable: HTTP 404

## Trusted services named in attacks

Reports describe these as part of an attack, but they are services many organisations depend on, so they are never blocked here. Attackers abuse them (a messaging API as C2, a code host for payloads) or compromise them. If you do not use one, consider blocking it yourself; if you do, hunt for unusual use.

| Indicator | Role | Publishers | Last reported |
|---|---|---|---|
| `hxxps://github[.]com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.msi` | payload delivery | Elastic Security Labs, Huntress, Securelist | 2026-11-05 |
| `hxxps://webhook[.]site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb` | exfiltration | BleepingComputer, Elastic Security Labs | 2026-11-18 |
| `hxxps://github[.]com/LINYIQ66/kopi-agent` | listed ioc | Symantec Threat Intelligence | 2026-12-22 |
| `hxxps://pastebin[.]com/raw/sVvZph7V` | payload delivery | Securelist | 2026-12-16 |
| `hxxps://github[.]com/969broken/sfasf/raw/refs/heads/main/S_eStatement.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/A5566as/bnzpdf/raw/refs/heads/main/Invoice-2025-089-12.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/A5566as/sca/raw/refs/heads/main/Invoice-2025-089.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/Aq5066as/2pdf2/raw/refs/heads/main/2026pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/Asd746511/as/raw/refs/heads/main/PDF-10021.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/Denny12345-maker/km/raw/refs/heads/main/Statement-161.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/Denny12345-maker/mjk/raw/refs/heads/main/Statement-161.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/RickSanchezTheBestDev/testovir13/raw/refs/heads/main/update.zip` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/aei1988business-design/POlICE/raw/refs/heads/main/Inder-POL.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/americabarash-collab/154POLICE/raw/refs/heads/main/1504-Pdf.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/americabarash-collab/PDF161/raw/refs/heads/main/Statement-161.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/americabarash-collab/S164/raw/refs/heads/main/Ren164.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/anaelmisrad26-star/198pp/raw/refs/heads/main/GOV_Editio-198n.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/aq5066a1/bnzpdf/raw/refs/heads/main/israel-154-pdf.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/asulinjoseph-netizen/198p/raw/refs/heads/main/Run-2995-03-177.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/asxdc3aa-beep/Run/raw/refs/heads/main/Avast-2025.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/barbi-glitch/RUN/raw/refs/heads/main/police15-PDF.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/bermanmichael-netizen/SecurityPDF/raw/refs/heads/main/SocialPDF.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/bermanmichael-netizen/ll/raw/refs/heads/main/144pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/biccle/pdf144/raw/refs/heads/main/2026-144pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/bruriastern-svg/qc/raw/refs/heads/main/police15504-pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/chana-prog/pdf1610/raw/refs/heads/main/1504-PDF.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/chana-prog/police/raw/refs/heads/main/15police-pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/chana-prog/police144/raw/refs/heads/main/PDF114.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/chana-prog/police18/raw/refs/heads/main/Statement-1601.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/compu1986-design/olg/raw/refs/heads/main/IL-2025-pdf.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dalev2000/police/raw/refs/heads/main/2026pdf.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dalev2000/police88/raw/refs/heads/main/Statement-188.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/davidspitzer46-web/RUN/raw/refs/heads/main/POLICE-96PDF.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/davidspitzer46-web/RUN1/raw/refs/heads/main/POLICE-PDF162.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dfgf25/POLICE/raw/refs/heads/main/__15police-pdf%20-%20%D7%A2%D7%95%D7%AA%D7%A7.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dfgf25/bd/raw/refs/heads/main/__15police-pdf%20-%20%D7%A2%D7%95%D7%AA%D7%A7.exe.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dfgf25/bdf/raw/refs/heads/main/%E2%80%8F%E2%80%8F15police-pdf%20-%20%D7%A2%D7%95%D7%AA%D7%A7.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dobrore-eng/p/raw/refs/heads/main/Invoice_2025_00847.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dobrore-eng/pdf-1150/raw/refs/heads/main/pdf4025.exe` | listed ioc | Group-IB | 2026-12-16 |
| `hxxps://github[.]com/dobrore-eng/pdf/raw/refs/heads/main/Invoice_2025_00847.exe` | listed ioc | Group-IB | 2026-12-16 |

## Changes since the previous release

Compared with release 20261229T042540Z: 23 added to blocking, 91 removed.

**Added**, highest priority first:

- `00b0be8deed075f09f85b8e332a87f6a0198bef22f1befea8a2ed97330fe0481` malware file, medium confidence (Fortinet Threat Research)
- `151f1dc713682fe3c3f6afdee1b53443d3f09e47181a01be972a940e79369186` malware file, medium confidence (Fortinet Threat Research)
- `4715fa7403f4a51241e13b356ee014b22621bf734aed98a6d0412f664095ed9f` malware file, medium confidence (Fortinet Threat Research)
- `5ae40ee70bee501a46bcf0f5ed89f483e86caa9fe501182290360f44b0a0d2e1` malware file, medium confidence (Fortinet Threat Research)
- `74116835c2b69ba598f6008c968724950a5bb79e83293432ddc9176b2269f120` malware file, medium confidence (Fortinet Threat Research)
- `8579c60643bcd73be3eaab3ae8413f013b234cdd5b641f7a03a0b406d78e8e96` malware file, medium confidence (Fortinet Threat Research)
- `145[.]79[.]140[.]47` c2, medium confidence (Unit 42)
- `51[.]146[.]240[.]110` c2, medium confidence (Unit 42)
- `58[.]187[.]49[.]229` payload delivery, medium confidence (Unit 42)
- `qimor[.]live` payload delivery, medium confidence (Jamf Threat Labs)
- `webdrift[.]digital` payload delivery, medium confidence (Jamf Threat Labs)
- `0b24eff0b09dee087fbd1a2e8f1439a33eafa41e0a71afb7cd5cca1feedb571e` malware file, medium confidence (Jamf Threat Labs)
- `0000575fb41d99e30d8bb2086b75afbc` malware file, medium confidence (AhnLab ASEC)
- `004ca76e35257dbac250c0a9aea63564` malware file, medium confidence (AhnLab ASEC)
- `00f6e7634d2deb41a93aa46187d14d97` malware file, medium confidence (AhnLab ASEC)
- `0179b9ac1670299be8b7778f1ab8d8db` malware file, medium confidence (AhnLab ASEC)
- `0365403a1e44e6399fce614c896df38e` malware file, medium confidence (AhnLab ASEC)
- `edata[.]psmassessoria[.]com` listed ioc, low confidence (Fortinet Threat Research)
- `infra[.]grupoatpv[.]com` listed ioc, low confidence (Fortinet Threat Research)
- `intra[.]lpcontabil[.]com` listed ioc, low confidence (Fortinet Threat Research)
- `intranet[.]bupcartorios[.]com` listed ioc, low confidence (Fortinet Threat Research)
- `rect[.]edgefiscal[.]com` listed ioc, low confidence (Fortinet Threat Research)
- `usuario[.]mdfiscal[.]com` listed ioc, low confidence (Fortinet Threat Research)

**Removed:**

- `arenapex[.]cloud`: reported as payload delivery; passed every safety check / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device
- `cladesktop-apps[.]com`: reported as payload delivery; passed every safety check / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device
- `d32tpl7xt7175h[.]cloudfront[.]net`: past its 90-day blocking lifetime, counted from first publication
- `ddncsoso[.]com`: past its 90-day blocking lifetime, counted from first publication
- `grillrecipespro[.]com`: reported as c2; passed every safety check / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device
- `last-version[.]install-2026[.]com`: reported as payload delivery; passed every safety check / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device
- `my-3lyt6wcp[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-662ylt3w[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-6g16qsfe[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-goq6xmbm[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-h3qli6kq[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-qc39r814[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-sv7c1fzs[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-u0up9qri[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-vtsdod2n[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `my-wgoxp32b[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `niceer[.]net`: reported as listed ioc; passed every safety check / 2 publishers, but some cite one another: counted as 1 independent source / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device or a person who opened a phishing page (the report gives it no role), so check the device and that person's account
- `nicewayrealestate[.]cc`: reported as phishing; passed every safety check / held back by validation (REVIEW): registration data unavailable: HTTP 404
- `oisadjfoinsiduhfnoisdnfosdnoifnsoid[.]pages[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `osc-cdn[.]com`: past its 90-day blocking lifetime, counted from first publication
- `pdf-supoort[.]com`: reported as listed ioc; passed every safety check / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device or a person who opened a phishing page (the report gives it no role), so check the device and that person's account
- `pub-0173d1566dcd4fd49fa25f11f14bfe4c[.]r2[.]dev`: past its 90-day blocking lifetime, counted from first publication
- `workerstats[.]net`: reported as listed ioc; passed every safety check / 2 publishers, but some cite one another: counted as 1 independent source / suspended by the registrar or registry: it does not resolve; search your DNS logs for it, a lookup suggests an infected device or a person who opened a phishing page (the report gives it no role), so check the device and that person's account
- `wps-cn[.]com`: past its 90-day blocking lifetime, counted from first publication
- `wsweb03[.]blob[.]core[.]windows[.]net`: past its 90-day blocking lifetime, counted from first publication

## Reports in this release

889 articles contributed blocking or hunting indicators, newest first.

| Published | Publisher | Report | Blocking | Hunting |
|---|---|---|---|---|
| 2026-12-29 | Fortinet Threat Research | [Portuguese Pop-Up Campaign Uses Browser Extensions to Steal Financial Data](<https://feeds.fortinet.com/~/978196715/0/fortinet/blog/threat-research~Portuguese-PopUp-Campaign-Uses-Browser-Extensions-to-Steal-Financial-Data>) | 12 | 2 |
| 2026-12-28 | Elastic Security Labs | [How we traced an AWS intrusion to three CyberStrikeAI hosts](<https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-intrusion-infrastructure>) | 3 | 2 |
| 2026-12-28 | Unit 42 | [Abuse With RMMs: The Needle in a Haystack](<https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/>) | 17 | 15 |
| 2026-12-28 | Group-IB | [CaravanCrawler: AI Agents Break Into Systems Across Uzbekistan in 16 Hours](<https://www.group-ib.com/blog/caravancrawler-ai-agents-uzbekistan/>) | 0 | 1 |
| 2026-12-28 | Huntress | [Public "Halo2Shell" Exploit Gives Unauthenticated Attackers SYSTEM Access on HaloPSA Servers](<https://www.huntress.com/blog/halo2shell-halopsa>) | 3 | 0 |
| 2026-12-23 | Socket | [pyxcp Supply Chain Compromise Uncovers Widespread Malware Distribution Across GitHub](<https://socket.dev/blog/pyxcp-compromise?utm_medium=feed>) | 3 | 1 |
| 2026-12-23 | Socket | [6 Malicious Chrome Extensions Pose as Rust Game Companions to Steal Steam Sessions](<https://socket.dev/blog/rust-steam-chrome-extensions?utm_medium=feed>) | 19 | 2 |
| 2026-12-23 | Jamf Threat Labs | [RPG Stealer: signed macOS stealer and RAT posing as a Chrome updater](<https://www.jamf.com/blog/rpg-stealer-signed-macos-stealer/>) | 3 | 0 |
| 2026-12-23 | ReversingLabs | [Threat Researcher's Notebook: NukeRAT](<https://www.reversinglabs.com/blog/threat-researchers-notebook-nukerat>) | 7 | 0 |
| 2026-12-23 | Securelist | [The signed checkpoint that told two different stories: the Verus-Ethereum incident](<https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/>) | 2 | 0 |
| 2026-12-23 | Group-IB | [Anatomy of a Linux Kill-Chain: Phantom Droppers, Rootkits, and the Criticality of Ecosystem-Wide Incident Response](<https://www.group-ib.com/blog/linux-kill-chain-phantom-dropper-rootkit/>) | 0 | 1 |
| 2026-12-23 | Cyble | [Cargo Hijack: Three-Pronged Attack on European Logistics](<https://cyble.com/blog/cargo-hijack-attack-on-european-logistics/>) | 30 | 4 |
| 2026-12-23 | Microsoft Threat Intelligence | [Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access](<https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/>) | 23 | 1 |
| 2026-12-22 | ReversingLabs | [Threat Hunters Notebook: How ‘Stack Strings’ Work](<https://www.reversinglabs.com/blog/threat-hunters-notebook-how-stack-strings-work>) | 1 | 0 |
| 2026-12-22 | Symantec Threat Intelligence | [Cloverworm: North Korean APT uses AI to Help Compromise More Than 1,900 Crypto and Financial Victims](<https://www.security.com/threat-intelligence/cloverworm-crypto-north-korea-ai>) | 21 | 33 |
| 2026-12-22 | AhnLab ASEC | [November 2026 Infostealer Trend Report](<https://asec.ahnlab.com/en/97437/>) | 5 | 0 |
| 2026-12-22 | Socket | [PyMilvus Supply Chain Attack Targets Cloud and AI Developer Credentials](<https://socket.dev/blog/pymilvus-compromise?utm_medium=feed>) | 3 | 0 |
| 2026-12-21 | ReversingLabs | [Threat Bulletin: Attack Script and PoC Exploit Implementations for Node.js V8 JSON.parse Vulnerability](<https://www.reversinglabs.com/blog/threat-bulletin-attack-script-and-poc-exploit-implementations-for-nodejs-v8-jsonparse-vulnerability>) | 1 | 0 |
| 2026-12-21 | Proofpoint Threat Insight | [Security Brief: Emerging Threats ARTEX Signatures Available for the Community](<https://www.proofpoint.com/us/blog/threat-insight/security-brief-emerging-threats-artex-signatures-available-community>) | 1 | 0 |
| 2026-12-21 | Seqrite | [Anatomy of a Memory-Only Sorry Ransomware Deployment: NemesIIS](<https://www.seqrite.com/blog/anatomy-of-a-memory-only-sorry-ransomware-deployment-nemesiis/>) | 7 | 0 |
| 2026-12-19 | BleepingComputer | [Fake fixes in OpenAI Codex, Claude Code GitHub Issues push malware](<https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/>) | 1 | 0 |
| 2026-12-18 | Elastic Security Labs | [SUOMIRAT: Meet the Rust backdoor distributed via KongTuke with worm capabilities](<https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke>) | 16 | 5 |
| 2026-12-18 | Unit 42 | [The Com’s Identity-Centric Extortion Operations Are Using Cloud-Enabled Lateral Movement](<https://unit42.paloaltonetworks.com/identity-extortion-cloud-lateral-movement/>) | 2 | 1 |
| 2026-12-18 | Censys | [Gophish at Global Scale: Tracing a Multi-Continent Phishing Campaign](<https://censys.com/blog/gophish-at-global-scale-tracing-a-multi-continent-phishing-campaign/>) | 3 | 2 |
| 2026-12-18 | Securelist | [A new Rekoobe variant seen in the wild](<https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/>) | 11 | 0 |
| 2026-12-18 | ReversingLabs | [Spectra Analyze in Action: Decomposing BubbleLoader](<https://www.reversinglabs.com/blog/spectra-analyze-in-action-decomposing-bubbleloader>) | 1 | 0 |
| 2026-12-17 | Cisco Talos | [Pour one out for our incident response friends](<https://blog.talosintelligence.com/pour-one-out-for-our-incident-response-friends/>) | 10 | 0 |
| 2026-12-17 | Zscaler ThreatLabz | [Automated C2 Extraction For The Warden Information Stealer](<https://www.zscaler.com/blogs/security-research/automated-c2-extraction-warden-information-stealer>) | 2 | 0 |
| 2026-12-17 | AhnLab ASEC | [Beware of Phishing Emails Disguised as Requests for Shipping Cost Estimates](<https://asec.ahnlab.com/en/97358/>) | 3 | 0 |
| 2026-12-17 | Fortinet Threat Research | [From Edge Device to Backdoor: Inside a Multi-Architecture VShell Campaign](<https://feeds.fortinet.com/~/977269583/0/fortinet/blog/threat-research~From-Edge-Device-to-Backdoor-Inside-a-MultiArchitecture-VShell-Campaign>) | 1 | 0 |
| 2026-12-17 | ANY.RUN | [NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers](<https://any.run/cybersecurity-blog/nemesiis-ethersnake-backdoor/>) | 6 | 1 |
| 2026-12-17 | SANS Internet Storm Center | [Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest Diary&#x5d;, (Thu, Dec 17th)](<https://isc.sans.edu/diary/rss/33596>) | 3 | 0 |
| 2026-12-17 | Symantec Threat Intelligence | [Mooncrack: Attacker Targets AI Gateways for Cloud Takeover and Credential Theft](<https://www.security.com/threat-intelligence/mooncrack-ai-gateway-credential-theft>) | 2 | 0 |
| 2026-12-17 | Silent Push | [Silent Push Uncovers a Ballet Voting Scheme that Steals Your WhatsApp](<https://www.silentpush.com/blog/pointe-fisher/>) | 0 | 2 |
| 2026-12-17 | ESET WeLiveSecurity | [Trading in trouble: GhostBroker roots Android devices while DarkSwordBroker targets iOS](<https://www.eset.com/blog/en/research/trading-trouble-ghostbroker-roots-android-devices-darkswordbroker-targets-ios/>) | 1 | 1 |
| 2026-12-16 | ESET WeLiveSecurity | [IIS servers under siege: Inside a week of mass NemesIIS exploitation](<https://www.eset.com/blog/en/research/iis-servers-siege-week-nemesiis-exploitation/>) | 0 | 4 |
| 2026-12-16 | Proofpoint Threat Insight | [Killing Me Softly: TA393 Hackers-for-Hire Cultivate Gulf Targets for Credential Phishing](<https://www.proofpoint.com/us/blog/threat-insight/killing-me-softly-ta393-hackers-hire-cultivate-gulf-targets-credential-phishing>) | 11 | 7 |
| 2026-12-16 | Check Point Research | [One Exploit, Many Actors: Inside the First 34 Hours of CVE-2026-142748 Attacks on IIS](<https://research.checkpoint.com/2026/one-exploit-many-actors-inside-the-first-34-hours-of-cve-2026-142748-attacks-on-iis/>) | 24 | 6 |
| 2026-12-16 | Huntress | [Inside the Lorem Ipsum Loader](<https://www.huntress.com/blog/inside-lorem-ipsum-loader>) | 10 | 4 |
| 2026-12-16 | Silent Push | [Inside a NemesIIS (CVE-2026-142748) Exploitation Attempt](<https://www.silentpush.com/blog/inside-nemesiis-cve-2026-142748-exploitation-attempt/>) | 5 | 0 |
| 2026-12-16 | Securelist | [Pickle attacks: how threat actors use AI models and PyInstaller for stealthy code execution](<https://securelist.com/python-pickle-exploitation/122317/>) | 18 | 13 |
| 2026-12-16 | Group-IB | [Operation Fake Badge: From GitHub-Hosted Lures to Remote Access Infrastructure](<https://www.group-ib.com/blog/operation-fake-badge/>) | 183 | 288 |
| 2026-12-16 | Recorded Future Insikt Group | [HashWhisker: A New Windows RAT with 22 Commands](<https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis>) | 0 | 1 |
| 2026-12-15 | BleepingComputer | [AI-powered attack hijacked DEUTZ SerDia updates to push infostealer](<https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/>) | 0 | 1 |
| 2026-12-15 | Unit 42 | [Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2](<https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/>) | 10 | 7 |
| 2026-12-15 | Huntress | [A TerminalFix Lure to Hands-on-Keyboard Intrusion](<https://www.huntress.com/blog/terminalfix-lure-hands-on-keyboard-intrusion>) | 2 | 3 |
| 2026-12-15 | Socket | [Bex Supply Chain Attack Exfiltrates Cloud and Kubernetes Credentials Through Public GitHub Actions Logs](<https://socket.dev/blog/bex-compromise?utm_medium=feed>) | 4 | 0 |
| 2026-12-15 | ANY.RUN | [Holiday Phishing 2026: Building SOC Resilience Ahead of Christmas and New Year](<https://any.run/cybersecurity-blog/holiday-phishing-2026/>) | 12 | 4 |
| 2026-12-15 | Securelist | [Tracking Silver Fox in Belarus: from messenger phishing to ValleyRAT](<https://securelist.com/tr/valleyrat-targets-belarus/122281/>) | 6 | 2 |
| 2026-12-15 | ReversingLabs | [Threat Bulletin: Additional NemesIIS Detection Signals](<https://www.reversinglabs.com/blog/threat-bulletin-additional-nemesiis-detection-signals>) | 3 | 0 |
| 2026-12-15 | Sophos Threat Research | [Additional details on Cisco FMC attacks delivering Cyclops Blink](<https://www.sophos.com/en-us/blog/additional-details-on-cisco-fmc-attacks-delivering-cyclops-blink>) | 1 | 4 |
| 2026-12-14 | BleepingComputer | [Hackers poison Popup Maker plugin feed to backdoor WordPress websites](<https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/>) | 0 | 1 |
| 2026-12-14 | Silent Push | [IOFA Feeds Flag 100 New Google Impersonation Domains as They Are Set Up](<https://www.silentpush.com/blog/google-impersonation-domains-iofa/>) | 3 | 2 |
| 2026-12-14 | Socket | [19 Malicious Firefox Add-ons Steal Banking Credentials From Banco do Brasil Corporate Customers](<https://socket.dev/blog/malicious-firefox-add-ons-banco-do-brasil?utm_medium=feed>) | 58 | 3 |
| 2026-12-14 | Microsoft Threat Intelligence | [Agentic offensive framework used in software supply chain attack affecting hundreds](<https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>) | 7 | 7 |
| 2026-12-14 | Huntress | [Aurora Ransomware: From VPN Access to Encryption](<https://www.huntress.com/blog/aurora-ransomware>) | 0 | 2 |
| 2026-12-14 | The DFIR Report | [CrushFTP Exploit Leads to Data Exfiltration and INC Ransomware](<https://thedfirreport.com/2026/12/14/crushftp-exploit-leads-to-data-exfiltration-and-inc-ransomware/>) | 4 | 5 |
| 2026-12-14 | Huntress | [Hostile Harbor Phishing Kit: Scripted Account Takeover \| Huntress](<https://www.huntress.com/blog/hostile-harbor-phishing-kit>) | 26 | 6 |
| 2026-12-14 | SANS Internet Storm Center | [Multiple Stages Phishing with Lure Stored in an HTML \<div\>, (Mon, Dec 14th)](<https://isc.sans.edu/diary/rss/33622>) | 1 | 2 |
| 2026-12-14 | Silent Push | [Cairn AI Agent Campaign Targets Cloud Credentials](<https://www.silentpush.com/blog/cairn-ai-agent-campaign-cloud-credentials/>) | 10 | 0 |
| 2026-12-12 | AhnLab ASEC | [Beware of phishing emails being circulated to disguise themselves as requests to verify shipping documents related to maritime transport](<https://asec.ahnlab.com/en/97144/>) | 8 | 1 |
| 2026-12-11 | Socket | [Zotero MCP Server Compromise Delivers Malfunctioning Windows and macOS Malware](<https://socket.dev/blog/zotero-mcp-compromise?utm_medium=feed>) | 7 | 6 |
| 2026-12-11 | Microsoft Threat Intelligence | [Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](<https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/>) | 6 | 5 |
| 2026-12-11 | Microsoft Threat Intelligence | [ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard’s .NET arsenal](<https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/>) | 6 | 0 |
| 2026-12-11 | Malware Traffic Analysis | [2026-12-10: DowntheDRAIN infostealer infection from Macfinger ClickFix Campaign](<https://www.malware-traffic-analysis.net/2026/12/10/index.html>) | 6 | 0 |
| 2026-12-11 | SANS Internet Storm Center | [NemesiIIS Malware Upload, (Thu, Dec 10th)](<https://isc.sans.edu/diary/rss/33602>) | 1 | 1 |
| 2026-12-11 | Datadog Security Labs | [NemesIIS (CVE-2026-142748): Remote code execution in IIS](<https://securitylabs.datadoghq.com/articles/nemesiis-exploitation-and-detection/>) | 6 | 1 |
| 2026-12-10 | Silent Push | [NemesIIS: Which of your IIS assets are exposed to CVE-2026-142748?](<https://www.silentpush.com/blog/cve-2026-142748-nemesiis-exposed-aspnet-pages/>) | 0 | 1 |
| 2026-12-10 | Elastic Security Labs | [Beyond the exploit: Hunting NemesIIS post-exploitation in the wild](<https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis>) | 20 | 7 |
| 2026-12-10 | Google Threat Intelligence / Mandiant | [From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework](<https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework/>) | 18 | 0 |
| 2026-12-10 | Cisco Talos | [Planning for the holidays, and your next cybersecurity event](<https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/>) | 8 | 0 |
| 2026-12-10 | Malwarebytes Labs | [Malicious Chrome extension secretly redirects your bank transfer](<https://www.malwarebytes.com/blog/threat-intel/2026/12/malicious-chrome-extension-secretly-redirects-your-bank-transfer-to-attackers>) | 2 | 3 |
| 2026-12-10 | Volexity | [StormBamboo Exploits a Disaster in Nepal for Targeted Spear Phishing](<https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/>) | 8 | 10 |
| 2026-12-10 | Malwarebytes Labs | [Lattice loader uses Deno to deliver RATs to Windows PCs](<https://www.malwarebytes.com/blog/threat-intel/2026/12/lattice-loader-uses-deno-to-deliver-rats-to-windows-pcs>) | 6 | 0 |
| 2026-12-10 | Securelist | [Critical RCE vulnerability in Microsoft IIS ASP.NET (CVE-2026-142748)](<https://securelist.com/tr/cve-2026-142748-nemesiis/122238/>) | 3 | 0 |
| 2026-12-10 | Fortinet Threat Research | [Malicious Customer Complaints Deliver a New RMM Tool and PureHVNC RAT](<https://feeds.fortinet.com/~/976502435/0/fortinet/blog/threat-research~Malicious-Customer-Complaints-Deliver-a-New-RMM-Tool-and-PureHVNC-RAT>) | 2 | 1 |
| 2026-12-10 | Elastic Security Labs | [PHANTOMPULSE revisited: a new resolver and persistent PowerShell](<https://www.elastic.co/security-labs/threat-command/phantompulse-blockchain-c2-powershell>) | 3 | 1 |
| 2026-12-10 | Group-IB | [CyberSuperMan’s Intrusion: How an AI Agent Targeted Micro-Lending Platforms](<https://www.group-ib.com/blog/cybersuperman-ai-agent/>) | 18 | 4 |
| 2026-12-10 | Huntress | [Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET](<https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet>) | 47 | 6 |
| 2026-12-10 | Zscaler ThreatLabz | [CVE-2026-142748: Pre-Authentication Remote Code Execution in IIS and ASP.NET Framework](<https://www.zscaler.com/blogs/security-research/cve-2026-142748-pre-authentication-remote-code-execution-iis-and-asp-net>) | 14 | 2 |
| 2026-12-10 | Cisco Talos | [CVE-2026-142748 (NemesIIS) and CVE-2026-145705 (IIS2Bleed)](<https://blog.talosintelligence.com/cve-2026-142748-nemesiis-exploitation/>) | 29 | 4 |
| 2026-12-10 | Darktrace | [NemesIIS (CVE-2026-142748): Exploitation, Investigation and Defensive Priorities](<https://www.darktrace.com/blog/nemesiis-cve-2026-142748-exploitation-investigation-and-defensive-priorities>) | 98 | 25 |
| 2026-12-09 | Arctic Wolf | [NemesIIS (CVE-2026-142748), Unauthenticated Remote Code Execution in ASP.NET on .NET Framework, Exploited Within Hours of Disclosure](<https://arcticwolf.com/resources/blog/nemesiis-cve-2026-142748-unauthenticated-remote-code-execution-in-asp-net-on-net-framework-exploited/>) | 28 | 7 |
| 2026-12-09 | Zscaler ThreatLabz | [China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack](<https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack>) | 3 | 0 |
| 2026-12-09 | Check Point Research | [Caspian Raven Targets Energy and Defense Across the Caucasus](<https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus/>) | 7 | 0 |
| 2026-12-09 | Huntress | [Drupal Webshell Attack Builds a Microsoft 365 Phishing Page](<https://www.huntress.com/blog/drupal-webshell-attack>) | 22 | 3 |
| 2026-12-09 | Symantec Threat Intelligence | [One Breach, Two Victims: Emperador Ransomware Group Pivots to Sister Company](<https://www.security.com/threat-intelligence/emperador-ransomware-pivots-affiliate>) | 24 | 1 |
| 2026-12-09 | Rapid7 | [NemesIIS (CVE-2026-142748): Critical Unauthenticated Remote Code Execution In Microsoft .NET Framework](<https://www.rapid7.com/blog/post/etr-nemesiis-cve-2026-142748-critical-unauthenticated-remote-code-execution-in-microsoft-net-framework>) | 19 | 6 |
| 2026-12-09 | Sophos Threat Research | [NemesIIS (CVE-2026-142748) exploitation targets ASP.NET machine keys](<https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys>) | 1 | 0 |
| 2026-12-08 | Microsoft Threat Intelligence | [ClickFix campaign targets crypto users with AI coding agent](<https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/>) | 8 | 4 |
| 2026-12-08 | Huntress | [QuickBooks Tech Support Scam Hides an Account in QBO](<https://www.huntress.com/blog/quickbooks-tech-support-scam>) | 13 | 3 |
| 2026-12-08 | Sophos Threat Research | [Agentic AI framework drives web application attack](<https://www.sophos.com/en-us/blog/agentic-ai-framework-drives-web-application-attack>) | 0 | 1 |
| 2026-12-07 | Socket | [Over 3,500 GitHub Repositories Distribute Mops Stealer Through Fake Software Downloads](<https://socket.dev/blog/github-mops-stealer?utm_medium=feed>) | 35 | 29 |
| 2026-12-07 | BleepingComputer | [Hackers flood GitHub with fake Windows apps to spread infostealers](<https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/>) | 1 | 1 |
| 2026-12-07 | BleepingComputer | [Hackers exploit NVIDIA driver flaws in NHN Cloud hypervisor breach](<https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/>) | 2 | 0 |
| 2026-12-07 | BleepingComputer | [Grand Theft Access: How GTA VI Became a Lure in a Cybercrime Ecosystem](<https://www.bleepingcomputer.com/news/security/grand-theft-access-how-gta-vi-became-a-lure-in-a-cybercrime-ecosystem/>) | 2 | 3 |
| 2026-12-04 | BleepingComputer | [G.SKILL website hacked to distribute malware in software downloads](<https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/>) | 1 | 0 |
| 2026-12-04 | BleepingComputer | [Hackers use 820 YouTube videos to spread Roblox-themed malware](<https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/>) | 5 | 5 |
| 2026-12-04 | Check Point Research | [Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>) | 78 | 41 |
| 2026-12-03 | Cisco Talos | [The Good Chocolate](<https://blog.talosintelligence.com/the-good-chocolate/>) | 8 | 0 |
| 2026-12-03 | Group-IB | [Patchwork Exposed: Revealing the Tradecraft and Operations](<https://www.group-ib.com/blog/patchwork-exposed/>) | 60 | 5 |
| 2026-12-03 | K7 Labs | [A primer on AI Skill Security](<https://labs.k7computing.com/index.php/a-primer-on-ai-skill-security/>) | 3 | 0 |
| 2026-12-03 | Securelist | [From EAGERBEE to PhantomNet 2026: tracing the links between backdoors and the HelloNet campaign in attacks on Russia](<https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/>) | 14 | 3 |
| 2026-12-03 | Cyble | [Decoding ShinyHunters: Separating the Real Operators from the Imposters](<https://cyble.com/blog/shinyhunters-mposters-vs-returning-operators/>) | 5 | 23 |
| 2026-12-03 | Microsoft Threat Intelligence | [Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor](<https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/>) | 5 | 7 |
| 2026-12-02 | Jamf Threat Labs | [LawfulRAT: a Rust-based macOS RAT that labels its remote control sessions as lawful support](<https://www.jamf.com/blog/lawfulrat-macos-rat/>) | 1 | 0 |
| 2026-12-02 | Arctic Wolf | [Agentic Intrusions in the Wild: Familiar Tactics at an Unprecedented Speed](<https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/>) | 7 | 0 |
| 2026-12-02 | ReversingLabs | [MoggyDay Hub: The Operation Behind the Fake GTA VI Launchers](<https://www.reversinglabs.com/blog/moggyday-hub-the-operation-behind-the-fake-gta-vi-launchers>) | 76 | 8 |
| 2026-12-02 | Unit 42 | [Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems](<https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/>) | 5 | 1 |
| 2026-12-02 | Sophos Threat Research | [Access granted: Backstage at an ARTEX financial campaign](<https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign>) | 5 | 0 |
| 2026-12-01 | Microsoft Threat Intelligence | [Threat actors use AI-assisted framework to target Linux systems](<https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/>) | 4 | 1 |
| 2026-12-01 | ESET WeLiveSecurity | [Silent takeover: New Android malware secretly streams screens](<https://www.eset.com/blog/en/research/silent-takeover-new-android-malware-secretly-streams-screens/>) | 2 | 1 |
| 2026-12-01 | ANY.RUN | [Major Cyber Attacks in November 2026: 5 Threats That Put US Businesses at Financial and Operational Risk](<https://any.run/cybersecurity-blog/major-cyber-attacks-november-2026/>) | 1 | 0 |
| 2026-11-30 | Unit 42 | [The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting](<https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/>) | 0 | 10 |
| 2026-11-30 | SentinelLabs | [Blinding LLM Agents \| Open-Source Tool Aims to Defeat AI-Assisted Reverse Engineering](<https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/>) | 7 | 0 |
| 2026-11-26 | Bitdefender Labs | [SYS010 Reloaded: The new malvertising campaign targeting Meta Business Accounts](<https://www.bitdefender.com/en-us/blog/labs/sys010-reloaded-malvertising-campaign-targeting-meta-business-accounts>) | 24 | 4 |
| 2026-11-25 | Cisco Talos | [Oh, is it Thanksgiving? I hadn’t noticed!](<https://blog.talosintelligence.com/oh-is-it-thanksgiving-i-hadnt-noticed/>) | 10 | 0 |
| 2026-11-25 | Group-IB | [MadApe: The Code That Opens the Door](<https://www.group-ib.com/blog/madape-the-code-that-opens-the-door/>) | 348 | 207 |
| 2026-11-25 | AhnLab ASEC | [Software Supply Chain Attack via the Official SoftwareOK Website: Tampering with Q-Dir and DesktopOK Installation Files](<https://asec.ahnlab.com/en/96827/>) | 4 | 1 |
| 2026-11-24 | Unit 42 | [Recent Trends and Tactics of Agentic AI Attacks](<https://unit42.paloaltonetworks.com/autonomous-ai-agent-threat-campaigns/>) | 0 | 4 |
| 2026-11-24 | Gen Digital | [Exposing the Gmail “Zero-Day” Behind Remus Stealer’s Email Interception Feature](<https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis>) | 6 | 0 |
| 2026-11-24 | Check Point Research | [Volant Manticore: Flying Under the Radar](<https://research.checkpoint.com/2026/volant-manticore-flying-under-the-radar/>) | 19 | 9 |
| 2026-11-24 | ANY.RUN | [LATAM’s Financial Fraud Ecosystem: Key Threats and Strategies for Business Protection](<https://any.run/cybersecurity-blog/latams-financial-fraud/>) | 4 | 0 |
| 2026-11-23 | Socket | [13 Malicious NuGet Packages Target .NET Developers With Fake Job Assessments](<https://socket.dev/blog/malicious-nuget-packages-fake-job-assessments?utm_medium=feed>) | 13 | 6 |
| 2026-11-23 | ReversingLabs | [Threat Researcher’s Notebook: SSO Vishing Campaign Associated with Emerging “Inception” Extortion Group](<https://www.reversinglabs.com/blog/threat-researchers-notebook-sso-vishing-campaign-associated-with-emerging-inception-extortion-group>) | 3 | 2 |
| 2026-11-23 | NVISO Labs | [ARTEX leads to persistent ZQAgent backdoor](<https://blog.nviso.eu/2026/11/23/artex-fog0003-zqagent-backdoor/>) | 10 | 1 |
| 2026-11-23 | NVISO Labs | [ARTEX führt zu einer dauerhaften ZQAgent-Backdoor](<https://blog.nviso.eu/2026/11/23/https-blog-nviso-eu-2026-11-20-artex-fog0003-zqagent-backdoor-de/>) | 10 | 1 |
| 2026-11-23 | ANY.RUN | [Holiday Lures, Real Threats: 5 Thanksgiving and Black Friday Campaigns from 2026](<https://any.run/cybersecurity-blog/thanksgiving-black-friday-cyber-threats-2026/>) | 19 | 8 |
| 2026-11-23 | Seqrite | [From Phishing Email to Azalea Agent: Uncovering a Multi-Stage Attack on Ukrainian Government Bodies](<https://www.seqrite.com/blog/from-phishing-email-to-azalea-agent-uncovering-a-multi-stage-attack-on-ukrainian-government-bodies/>) | 6 | 3 |
| 2026-11-23 | Malwarebytes Labs | [OXLoader abuses DLL hijacking to distribute different malware families](<https://www.malwarebytes.com/blog/threat-intel/2026/11/oxloader-abuses-dll-hijacking-to-distribute-different-malware-families>) | 9 | 5 |
| 2026-11-23 | Seqrite | [CLoader Bot Campaign Targets Thai Organizations Through LuaJIT-Based Malware Delivery](<https://www.seqrite.com/blog/cloader-bot-campaign-targets-thai-organizations-through-luajit-based-malware-delivery/>) | 4 | 3 |
| 2026-11-22 | BleepingComputer | [Hackers exploit GL.iNet cloud flaw to infect routers, KVM devices](<https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/>) | 0 | 2 |
| 2026-11-20 | Unit 42 | [Dialing for Data: Inside the Com’s High-Profile Heists](<https://unit42.paloaltonetworks.com/com-affiliate-vishing-attacks/>) | 3 | 10 |
| 2026-11-20 | Bitdefender Labs | [Fake GTA VI PC client spreads malware through a ClickFix attack](<https://www.bitdefender.com/en-us/blog/labs/fake-gta-vi-pc-client-malware-clickfix>) | 8 | 1 |
| 2026-11-19 | Cisco Talos | [The internet needs a nap (and you do, too)](<https://blog.talosintelligence.com/the-internet-needs-a-nap-and-you-do-too/>) | 10 | 0 |
| 2026-11-19 | AhnLab ASEC | [Attempts to Compromise Domestic Security Products via BYOVD: Beware of Malware Distribution Using Legitimate AI Tools to Disguise It](<https://asec.ahnlab.com/en/96708/>) | 5 | 0 |
| 2026-11-19 | AhnLab ASEC | [October 2026 Infostealer Trend Report](<https://asec.ahnlab.com/en/96698/>) | 3 | 0 |
| 2026-11-19 | Silent Push | [Silent Push Exposes North Korean Fake Construction Company](<https://www.silentpush.com/blog/nk-construction/>) | 0 | 1 |
| 2026-11-19 | Symantec Threat Intelligence | [Major African Stock Exchange Targeted in AI-Assisted Attack](<https://www.security.com/threat-intelligence/african-stock-exchange-ai-assisted-attack>) | 10 | 1 |
| 2026-11-19 | ReversingLabs | [Inside Turla’s Cereal: 12 Exchange loaders, older traces and new ways to hunt](<https://www.reversinglabs.com/blog/inside-turlas-cereal-12-exchange-loaders-older-traces-and-new-ways-to-hunt>) | 0 | 1 |
| 2026-11-19 | Zscaler ThreatLabz | [Attackers Exploit Optimizely Flaw To Inject Malicious JavaScript](<https://www.zscaler.com/blogs/security-research/attackers-exploit-optimizely-flaw-inject-malicious-javascript>) | 2 | 2 |
| 2026-11-18 | BleepingComputer | [Microsoft’s Agent Framework PyPI package compromised to steal credentials](<https://www.bleepingcomputer.com/news/security/microsofts-agent-framework-pypi-package-compromised-to-steal-credentials/>) | 0 | 1 |
| 2026-11-18 | AhnLab ASEC | [October 2026 Threat Trend Report on APT Attacks (South Korea)](<https://asec.ahnlab.com/en/96684/>) | 5 | 0 |
| 2026-11-18 | Rapid7 | [Open by Default, Already Occupied: Threat Actors are Renting your Compute](<https://www.rapid7.com/blog/post/tr-self-hosted-ai-renting-compute-exposed-servers>) | 0 | 4 |
| 2026-11-18 | Cisco Talos | [UAT-12643: Suspected North Korea-aligned actor blends blockchain resilience with targeted infostealing](<https://blog.talosintelligence.com/uat-12643-suspected-north-korea-aligned-actor-blends-blockchain-resilience-with-targeted-infostealing/>) | 0 | 4 |
| 2026-11-18 | Symantec Threat Intelligence | [Behind the Power Outage: Unmasking a New Intrusion Vector in Enterprise Infrastructure Tools](<https://www.security.com/threat-intelligence/power-management-software-attack-vector>) | 3 | 1 |
| 2026-11-18 | Securelist | [The forced audit: how AuditTeam’s OpsAgent framework masks ransomware as consulting](<https://securelist.com/auditteam-opsagent-forced-audit/122031/>) | 0 | 1 |
| 2026-11-18 | Censys | [MCH and Caishen: supply chain poisoning pushes iOS exploits](<https://censys.com/blog/mch-and-caishen-supply-chain-poisoning-pushes-ios-exploits/>) | 7 | 9 |
| 2026-11-18 | Socket | [Optimizely Supply Chain Attack Distributes Malware Across Global Brands](<https://socket.dev/blog/optimizely-supply-chain-attack?utm_medium=feed>) | 1 | 2 |
| 2026-11-18 | Darktrace | [Agentic attacks in the wild: Inside three ARTEX investigations](<https://www.darktrace.com/blog/agentic-attacks-in-the-wild-inside-three-artex-investigations>) | 3 | 10 |
| 2026-11-18 | Elastic Security Labs | [We caught the agent-framework PyPI compromise six minutes after it published](<https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published>) | 7 | 2 |
| 2026-11-17 | Socket | [Microsoft’s agent-framework PyPI package Compromised with Credential Stealer](<https://socket.dev/blog/agent-framework-pypi-package-compromised-with-credential-stealer?utm_medium=feed>) | 7 | 1 |
| 2026-11-17 | ReversingLabs | [OPTIMJACK: When Trusted JavaScript Becomes a Supply Chain Attack](<https://www.reversinglabs.com/blog/optimjack-when-trusted-javascript-becomes-a-supply-chain-attack>) | 2 | 3 |
| 2026-11-17 | Bitdefender Labs | [How AI Agents Become New Targets in GitHub Malware Campaign](<https://www.bitdefender.com/en-us/blog/labs/how-ai-agents-become-new-targets-in-github-malware-campaign>) | 13 | 0 |
| 2026-11-17 | ANY.RUN | [Fake FMCSA, DAT, and TIMOCOM Portals: 3 Cyberattacks Targeting US Logistics](<https://any.run/cybersecurity-blog/us-logistics-cyber-threats-3-campaigns/>) | 9 | 3 |
| 2026-11-17 | Securelist | [Operation ShadowCloud: cloud service–based backdoors targeting government networks in Asia and Africa. Part 2](<https://securelist.com/operation-shadowcloud-graphdoor/122005/>) | 11 | 22 |
| 2026-11-17 | Securelist | [Operation ShadowCloud: cloud service–based backdoors targeting government networks in Asia and Africa. Part 1](<https://securelist.com/operation-shadowcloud-gitdoor/122004/>) | 7 | 5 |
| 2026-11-17 | ReversingLabs | [Threat Researcher’s Notebook: BubbleLoader](<https://www.reversinglabs.com/blog/threat-researchers-notebook-bubbleloader>) | 2 | 0 |
| 2026-11-17 | BleepingComputer | [Optimizely hack infected CNN, Fox News, BBC, Salesforce sites with malware](<https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/>) | 0 | 1 |
| 2026-11-17 | Microsoft Threat Intelligence | [High volume phishing campaign uses Microsoft 365 outage lures to target multiple industry sectors](<https://www.microsoft.com/en-us/security/blog/2026/11/16/high-volume-phishing-campaign-uses-microsoft-365-outage-lures-target-multiple-industry-sectors-2/>) | 4 | 12 |
| 2026-11-17 | Darktrace | [GTA VI: Fake Downloads, Ransomware and Account Hijacking](<https://www.darktrace.com/blog/gta-vi-cyber-threats-fake-downloads-ransomware-and-account-hijacking>) | 1 | 1 |
| 2026-11-16 | Unit 42 | [QUIC and Covert: Novel HTTP/3-Powered RATs Target Southeast Asian Governments](<https://unit42.paloaltonetworks.com/custom-rats-target-southeast-asia-governments/>) | 31 | 7 |
| 2026-11-16 | Rapid7 | [Rapid7 Detected Exploitation of CVE-2026-90436 against Atlassian Confluence Data Center, N-able N-central also Exploited](<https://www.rapid7.com/blog/post/etr-rapid7-detected-exploitation-of-cve-2026-90436-against-atlassian-confluence-data-center-n-able-n-central-also-exploited>) | 0 | 1 |
| 2026-11-16 | Huntress | [CVE-2026-84869 in ScreenConnect Exploited to Run Malicious Files on MSP Technician Accounts](<https://www.huntress.com/blog/cve-2026-84869-screenconnect-technician-exploitation>) | 3 | 33 |
| 2026-11-16 | Malwarebytes Labs | [Fake Prime Gaming x FC 27 reward site harvests EA passwords and 2FA codes](<https://www.malwarebytes.com/blog/threat-intel/2026/11/fake-prime-gaming-x-fc-27-reward-site-harvests-ea-passwords-and-2fa-codes>) | 1 | 5 |
| 2026-11-16 | Symantec Threat Intelligence | [Typosquatters Copy Big Brands’ New Domains Within a Day of Registration](<https://www.security.com/threat-intelligence/typosquatting-new-brand-domains>) | 27 | 2 |
| 2026-11-16 | Securelist | [A USB worm’s second life: Retadup spreading CoffeeLoader](<https://securelist.com/retadup-delivers-coffeeloader/121908/>) | 12 | 4 |
| 2026-11-14 | Huntress | [Attackers use Crypto Exchange Names to Disguise Unauthorized Sessions on 100+ ScreenConnect Servers](<https://www.huntress.com/blog/fake-crypto-exchange-sessions-screenconnect>) | 6 | 3 |
| 2026-11-13 | Microsoft Threat Intelligence | [SCKit abuses ScreenConnect to deploy remote access and target technician sessions](<https://www.microsoft.com/en-us/security/blog/2026/11/13/sckit-abuses-screenconnect-deploy-remote-access-target-technician-sessions/>) | 21 | 4 |
| 2026-11-13 | Elastic Security Labs | [56 AWS API calls in 141 milliseconds: Inside an AI-run intrusion](<https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-cloudtrail-intrusion>) | 0 | 3 |
| 2026-11-13 | Huntress | [GeoVision Camera Software Abused to Deploy XMRig Cryptominer](<https://www.huntress.com/blog/geovision-camera-software-xmrig-cryptominer>) | 5 | 3 |
| 2026-11-13 | SANS Internet Storm Center | [Macfinger ClickFix campaign sends DownTheDRAIN infostealer for macOS, (Fri, Nov 13th)](<https://isc.sans.edu/diary/rss/33518>) | 3 | 0 |
| 2026-11-13 | Malware Traffic Analysis | [2026-11-12: SmartApeSG ClickFix campaign pushes CNCmachineRMS RAT](<https://www.malware-traffic-analysis.net/2026/11/12/index.html>) | 2 | 0 |
| 2026-11-12 | BleepingComputer | [New N-able "4EverAble2Shell" zero-day exploited hours after PoC released](<https://www.bleepingcomputer.com/news/security/new-n-able-4everable2shell-zero-day-exploited-hours-after-poc-released/>) | 0 | 1 |
| 2026-11-12 | Cisco Talos | [Never be afraid to ask questions](<https://blog.talosintelligence.com/never-be-afraid-to-ask-questions/>) | 10 | 0 |
| 2026-11-12 | Censys | [ARTEX and AI Attack Tools: Why Threat Intelligence Must Originate From First-Party Data](<https://censys.com/blog/artex-and-ai-attack-tools-why-threat-intelligence-must-originate-from-first-party-data/>) | 0 | 2 |
| 2026-11-12 | Unit 42 | [Attackers Use Autonomous AI to Target Semiconductor, Defense and Civil Society Sectors](<https://unit42.paloaltonetworks.com/cairn-framework-ai-autonomous-attacks/>) | 0 | 2 |
| 2026-11-12 | Huntress | [Crafty Microsoft Teams Booking Flow Disguises Device Code Phishing](<https://www.huntress.com/blog/crafty-microsoft-teams-booking-flow-disguises-device-code-phishing>) | 2 | 2 |
| 2026-11-12 | Fortinet Threat Research | [T-SQL Being Abused to Deliver Malware on Compromised MS SQL Servers](<https://feeds.fortinet.com/~/972883538/0/fortinet/blog/threat-research~TSQL-Being-Abused-to-Deliver-Malware-on-Compromised-MS-SQL-Servers>) | 2 | 5 |
| 2026-11-12 | Check Point Research | [PHP2Shell Exploitation on Check Point Gateway](<https://research.checkpoint.com/2026/php2shell-exploitation-on-check-point-gateway/>) | 8 | 2 |
| 2026-11-12 | Symantec Threat Intelligence | [How AI Revived a Stalled Attack on a U.S. Retailer](<https://www.security.com/threat-intelligence/ai-assisted-attack-us-retailer>) | 36 | 11 |
| 2026-11-12 | Bitdefender Labs | [Attackers turn NIKKE’s game launcher into malware](<https://www.bitdefender.com/en-us/blog/labs/nikke-game-launcher-malware>) | 1 | 2 |
| 2026-11-12 | Huntress | [SCKit Worm Installs Rogue ScreenConnect Clients and Session Cookie Relays Across Hundreds of Endpoints](<https://www.huntress.com/blog/sckit-worm-rogue-screenconnect>) | 21 | 6 |
| 2026-11-11 | BleepingComputer | [Active ScreenConnect attacks breach MSPs, impact dozens of organizations](<https://www.bleepingcomputer.com/news/security/active-screenconnect-attacks-breach-msps-impact-dozens-of-organizations/>) | 4 | 5 |
| 2026-11-11 | Microsoft Threat Intelligence | [The global socket: how threat actors are weaponizing GSocket for stealthy C2](<https://www.microsoft.com/en-us/security/blog/2026/11/11/global-socket-how-threat-actors-weaponizing-gsocket-stealthy-c2/>) | 3 | 8 |
| 2026-11-11 | Unit 42 | [The XG Files: Falcon C2 Flying Under The (Browser) Radar](<https://unit42.paloaltonetworks.com/falcon-c2-browser-compromise/>) | 22 | 5 |
| 2026-11-11 | AhnLab ASEC | [Beware of phishing emails disguised as quote requests (SnakeKeylogger)](<https://asec.ahnlab.com/en/96495/>) | 1 | 1 |
| 2026-11-11 | AhnLab ASEC | [Beware of phishing emails disguised as purchase order confirmation requests (Xloader)](<https://asec.ahnlab.com/en/96513/>) | 4 | 1 |
| 2026-11-11 | Securelist | [Citrus Ransomware: VLESS for traffic, Sn00py for encryption, and LLMs lending a hand](<https://securelist.com/citrus-ransomware/121879/>) | 5 | 2 |
| 2026-11-11 | Group-IB | [Inside The Server: 14 Months of Offensive Cyber Operations Targeting Europe](<https://www.group-ib.com/blog/offensive-cyber-operations-europe/>) | 4 | 4 |
| 2026-11-11 | Sophos Threat Research | [Malicious ScreenConnect deployments observed](<https://www.sophos.com/en-us/blog/malicious-screenconnect-deployments-observed>) | 1 | 1 |
| 2026-11-10 | Check Point Research | [Not All That Glitters Is Gold: Tracking CopperDragon’s Sparrow Framework Around the Globe](<https://research.checkpoint.com/2026/not-all-that-glitters-is-gold-tracking-copperdragons-sparrow-framework-around-the-globe/>) | 11 | 106 |
| 2026-11-10 | Huntress | [Beyond the clipboard: The evolving tradecraft of ClickFix](<https://www.huntress.com/blog/the-evolving-tradecraft-of-clickfix>) | 5 | 2 |
| 2026-11-10 | ANY.RUN | [Formbook Targets European Manufacturing and Technology Businesses with Localized Order Lures](<https://any.run/cybersecurity-blog/formbook-malware-analysis-november-2026/>) | 4 | 0 |
| 2026-11-10 | Recorded Future Insikt Group | [GhostFrame: A new ESXi Implant Linked to Settra Ransomware](<https://www.recordedfuture.com/blog/ghostframe-esxi-implant-settra-ransomware>) | 1 | 3 |
| 2026-11-09 | BleepingComputer | [Hackers exploit SSHole OpenSSH flaw to breach Linux systems](<https://www.bleepingcomputer.com/news/security/hackers-exploit-sshole-openssh-flaw-to-breach-linux-systems/>) | 1 | 0 |
| 2026-11-09 | Socket | [Malicious bee-js npm Release and Swarm Desktop Releases Deliver SleepyDuck Ethereum C2 Backdoor](<https://socket.dev/blog/bee-js-compromise?utm_medium=feed>) | 8 | 12 |
| 2026-11-09 | Fortinet Threat Research | [Analyzing an Illegal Android Gambling App Built with Flutter](<https://feeds.fortinet.com/~/972693755/0/fortinet/blog/threat-research~Analyzing-an-Illegal-Android-Gambling-App-Built-with-Flutter>) | 2 | 2 |
| 2026-11-09 | Huntress | [Inside an AhsayCBS Intrusion: Hidden Webshells, a CryptoMiner, and a C2 Implant](<https://www.huntress.com/blog/ahsaycbs-webshells>) | 36 | 3 |
| 2026-11-09 | Datadog Security Labs | [On the hunt for ARTEX: understanding agentic attacks in AWS environments](<https://securitylabs.datadoghq.com/articles/artex-agentic-attacks-aws-environments/>) | 1 | 0 |
| 2026-11-07 | Microsoft Threat Intelligence | [ARTEX abuse expands as cybercriminals target financial sector](<https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/>) | 0 | 8 |
| 2026-11-06 | Socket | [Shai-Hulud Descendant Surfaces in Malicious Ruby Gem That Steals Credentials and Poisons AI Tools](<https://socket.dev/blog/shai-hulud-descendant-malicious-ruby-gem?utm_medium=feed>) | 4 | 0 |
| 2026-11-06 | Seqrite | [Armorsteal Unpacked: Breaking Down a Python Malware Kit That Steals Data and Mines Crypto](<https://www.seqrite.com/blog/armorsteal-unpacked-breaking-down-a-python-malware-kit-that-steals-data-and-mines-crypto/>) | 5 | 8 |
| 2026-11-05 | Microsoft Threat Intelligence | [Threat actors use agentic AI tooling to find and abuse exposed secrets](<https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/>) | 0 | 1 |
| 2026-11-05 | Censys | [ARTEX: Agentic Asbestos](<https://censys.com/blog/artex-agentic-asbestos/>) | 0 | 10 |
| 2026-11-05 | Cisco Talos | [Bring a tent, I've got the coffee: Lessons from it-sa](<https://blog.talosintelligence.com/bring-a-tent-ive-got-the-coffee-lessons-from-it-sa/>) | 10 | 0 |
| 2026-11-05 | Microsoft Threat Intelligence | [Email threat landscape: Q3 2026 trends and insights](<https://www.microsoft.com/en-us/security/blog/2026/11/05/email-threat-landscape-q3-2026-trends-and-insights/>) | 6 | 3 |
| 2026-11-05 | AhnLab ASEC | [Analysis of Wpcdoor Attack Cases Spread via Korea-Based DVR Management Software](<https://asec.ahnlab.com/en/96477/>) | 1 | 0 |
| 2026-11-05 | Symantec Threat Intelligence | [New Lindnor Backdoor and Glut of Security Killers Used in Ransomware Attack on U.S. Org](<https://www.security.com/threat-intelligence/lindnor-new-backdoor-anubis-ransomware>) | 6 | 0 |
| 2026-11-05 | Securelist | [The SOC Files 5: Ghost in the pipeline, or a fileless SharePoint breach by Storm-2603](<https://securelist.com/storm-2603-fileless-toolshell-attack/121467/>) | 1 | 10 |
| 2026-11-05 | Group-IB | [From Streaming to Stealing: Mirax and the Rise of Server-side Android Device Takeover in META](<https://www.group-ib.com/blog/mirax-android-device-takeover-rat/>) | 2 | 0 |
| 2026-11-04 | Malwarebytes Labs | [The fake $750 Apple Cash reward that pays out nothing](<https://www.malwarebytes.com/blog/scams/2026/11/the-fake-750-apple-cash-reward-that-pays-out-nothing>) | 1 | 0 |
| 2026-11-04 | ReversingLabs | [Binance heist: what we know, and what RL sees in TraderTraitor's toolkit](<https://www.reversinglabs.com/blog/binance-heist-what-we-know-and-what-rl-sees-in-tradertraitors-toolkit>) | 21 | 12 |
| 2026-11-04 | BleepingComputer | [NIKKE PC game launcher hacked to spread remote access, data-stealing malware](<https://www.bleepingcomputer.com/news/security/nikke-pc-game-launcher-hacked-to-spread-remote-access-data-stealing-malware/>) | 0 | 1 |
| 2026-11-04 | SentinelLabs | [VerifiedIDA \| Making LLM-Driven Reverse Engineering Inspectable, Continuable and Reusable](<https://www.sentinelone.com/labs/verifiedida-making-llm-driven-reverse-engineering-inspectable-continuable-and-reusable/>) | 1 | 0 |
| 2026-11-04 | ESET WeLiveSecurity | [SlippyNunchucks hijacks Sogou Input Method’s brand promotion mechanism to distribute malware](<https://www.welivesecurity.com/en/eset-research/slippynunchucks-hijacks-sogou-input-methods-brand-promotion-mechanism-to-distribute-malware/>) | 1 | 1 |
| 2026-11-03 | BleepingComputer | [Google: LLMjacking attacks rack up $1 million in cloud AI charges](<https://www.bleepingcomputer.com/news/security/google-llmjacking-attacks-rack-up-1-million-in-cloud-ai-charges/>) | 0 | 1 |
| 2026-11-03 | Microsoft Threat Intelligence | [Fake-download campaign uses trojanized installers to deliver monetization payloads](<https://www.microsoft.com/en-us/security/blog/2026/11/03/fake-download-campaign-uses-trojanized-installers-deliver-monetization-payloads/>) | 9 | 3 |
| 2026-11-03 | KrebsOnSecurity | [Tech Firms Dismantle Botnet That Turned 1.3M TV Boxes Into Proxies](<https://krebsonsecurity.com/2026/11/tech-firms-dismantle-botnet-that-turned-1-3m-tv-boxes-into-proxies/>) | 0 | 1 |
| 2026-11-02 | BleepingComputer | [Google disrupts million-device XCPE Android malware botnet, bans TV box maker](<https://www.bleepingcomputer.com/news/security/google-disrupts-million-device-xcpe-android-malware-botnet-bans-tv-box-maker/>) | 0 | 4 |
| 2026-11-02 | Fortinet Threat Research | [BITTER Expands Its Arsenal with PapRAT](<https://feeds.fortinet.com/~/972208619/0/fortinet/blog/threat-research~BITTER-Expands-Its-Arsenal-with-PapRAT>) | 4 | 1 |
| 2026-11-02 | Rapid7 | [Additional Ivanti Connect Secure zero-days exploited in the wild (CVE-2026-111357, CVE-2026-118527)](<https://www.rapid7.com/blog/post/etr-additional-ivanti-connect-secure-zero-days-exploited-in-the-wild-cve-2026-111357-cve-2026-118527>) | 0 | 1 |
| 2026-11-02 | Securelist | [CyberStrikeAI in the wild: the use of AI in real-world attacks on organizations](<https://securelist.com/tr/cyberstrikeai-attacks/121715/>) | 8 | 4 |
| 2026-10-31 | Microsoft Threat Intelligence | [Inside a malicious Claude Code-branded extension and its persistent SSH backdoor](<https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/>) | 3 | 1 |
| 2026-10-30 | Silent Push | [North Korea’s Crypto Heists Start on the Open Internet](<https://www.silentpush.com/blog/north-korea-crypto-heists-open-internet/>) | 1 | 0 |
| 2026-10-30 | Silent Push | [North Korea’s Crypto Heists Start on the Open Internet](<https://www.silentpush.com/blog/north-korea-crypto-heists-open-internet/?utm_source=rss&utm_medium=rss&utm_campaign=north-korea-crypto-heists-open-internet>) | 1 | 0 |
| 2026-10-30 | Microsoft Threat Intelligence | [From help desk impersonation to AD CS abuse: Investigating ESC1 and ESC8 intrusion paths](<https://www.microsoft.com/en-us/security/blog/2026/10/30/help-desk-impersonation-ad-cs-abuse-investigating-esc1-esc8-intrusion-paths/>) | 3 | 0 |
| 2026-10-30 | BleepingComputer | [Malicious Claude Code extension on Cursor planted SSH backdoors](<https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/>) | 0 | 1 |
| 2026-10-30 | ReversingLabs | [Threat Researcher’s Notebook: How Attackers Redirect Crypto Payments](<https://www.reversinglabs.com/blog/threat-researchers-notebook-how-attackers-redirect-crypto-payments>) | 15 | 9 |
| 2026-10-30 | Sophos Threat Research | [Malicious Claude Code extension distributed through Cursor marketplace](<https://www.sophos.com/en-us/blog/malicious-claude-code-extension-distributed-through-cursor-marketplace>) | 0 | 1 |
| 2026-10-29 | BleepingComputer | [Polymarket halts trading after crypto-draining script breach, $2.5M traced](<https://www.bleepingcomputer.com/news/security/polymarket-halts-trading-after-crypto-draining-script-breach-25m-traced/>) | 0 | 1 |
| 2026-10-29 | Cisco Talos | [A quiet week in infosec \<.\<](<https://blog.talosintelligence.com/a-quiet-week-in-infosec/>) | 10 | 0 |
| 2026-10-29 | Sekoia | [Poisoned Source: APT29 Watering Holes Targets Mobile Devices](<https://www.sekoia.com/blog/poisoned-source-apt29-watering-holes-targets-mobile-devices-with-n-day-exploits>) | 10 | 7 |
| 2026-10-29 | AhnLab ASEC | [September 2026 Threat Trend Report on APT Attacks (South Korea)](<https://asec.ahnlab.com/en/96295/>) | 5 | 0 |
| 2026-10-29 | Malwarebytes Labs | [Malicious Firefox extensions impersonate popular crypto wallets](<https://www.malwarebytes.com/blog/news/2026/10/malicious-firefox-extensions-impersonate-popular-crypto-wallets>) | 0 | 6 |
| 2026-10-29 | Infoblox Threat Intel | [The Ultra Trail: From Viewer to Mailer](<https://www.infoblox.com/blog/threat-intelligence/the-ultra-trail-from-viewer-to-mailer/>) | 3 | 3 |
| 2026-10-29 | Symantec Threat Intelligence | [Sandbox Flipped to ‘Danger-Full-Access’: Unauthorized AI Relays Create Risk for Organizations](<https://www.security.com/threat-intelligence/openai-claude-unauthorized-relays>) | 9 | 18 |
| 2026-10-29 | Cisco Talos | [NIK C2: The new AI-enabled command-and-control framework](<https://blog.talosintelligence.com/nik-c2-new-ai-enabled-framework/>) | 0 | 3 |
| 2026-10-29 | Securelist | [Unknown APT uses NetamLoader to attack a Win10 OS customized for governments in Asia](<https://securelist.com/netamloader/121676/>) | 2 | 1 |
| 2026-10-29 | Group-IB | [MadApe: The Code That Opens the Door](<https://www.group-ib.com/blog/madape-microsoft-device-code-phishing-kit/>) | 348 | 207 |
| 2026-10-29 | SANS Internet Storm Center | [Yet Another ClickFix Campaign, (Wed, Oct 28th)](<https://isc.sans.edu/diary/rss/33466>) | 0 | 1 |
| 2026-10-29 | Sophos Threat Research | [AI used in Aur0ra ransomware testing and execution](<https://www.sophos.com/en-us/blog/ai-used-in-aur0ra-ransomware-testing-and-execution>) | 0 | 5 |
| 2026-10-28 | Huntress | [Managed for Malice: How Attackers Turn MDM into Remote Access](<https://www.huntress.com/blog/attackers-turn-mdm-into-remote-access>) | 1 | 7 |
| 2026-10-28 | ANY.RUN | [AI-Powered Malware & Phishing Analysis for SOC Teams: Cut Workload and Speed Up Response](<https://any.run/cybersecurity-blog/ai-malware-analysis-soc-teams/>) | 1 | 0 |
| 2026-10-28 | Group-IB | [False Protection, Emptied Accounts: The Seven Android Trojan Families Targeting Indian Banking Apps](<https://www.group-ib.com/blog/cyberdakait-seven-android-trojans-indian-banking/>) | 8 | 77 |
| 2026-10-28 | Cyble | [From Hijacked PBX to Stolen Trunk: INJ3CTOR3’s Campaign Evolves](<https://cyble.com/blog/hijacked-pbx-to-stolen-trunk-inj3ctor3s-campaign/>) | 11 | 6 |
| 2026-10-27 | Silent Push | [Omegatech Is Disrupted, and the Pressure on Bulletproof Hosting Keeps Building](<https://www.silentpush.com/blog/operation-omegaline-fbi-seizes-virtualine/>) | 0 | 1 |
| 2026-10-27 | Silent Push | [Omegatech Is Disrupted, and the Pressure on Bulletproof Hosting Keeps Building](<https://www.silentpush.com/blog/operation-omegaline-fbi-seizes-virtualine/?utm_source=rss&utm_medium=rss&utm_campaign=operation-omegaline-fbi-seizes-virtualine>) | 0 | 1 |
| 2026-10-27 | Censys | [Censys AI Agents: Automate Investigations and Amplify Your Threat Intel](<https://censys.com/blog/censys-ai-agents-automate-investigations-and-amplify-your-threat-intel/>) | 2 | 2 |
| 2026-10-27 | Socket | [Malicious Firefox Extensions Impersonate Phantom, Jupiter, and Bitget to Steal Wallet Secrets](<https://socket.dev/blog/firefox-wallet-impersonators?utm_medium=feed>) | 0 | 7 |
| 2026-10-27 | AhnLab ASEC | [September 2026 Infostealer Trend Report](<https://asec.ahnlab.com/en/96183/>) | 5 | 0 |
| 2026-10-27 | ANY.RUN | [SkyW4lker Exposed: A Growing Microsoft 365 Phishing Threat to American Enterprises](<https://any.run/cybersecurity-blog/skyw4lker-phishing-kit-analysis/>) | 115 | 63 |
| 2026-10-27 | Check Point Research | [Tricks from the Past deployed via signed ChatGPT and Claude binaries](<https://research.checkpoint.com/2026/tricks-from-the-past-deployed-via-signed-chatgpt-and-claude-binaries/>) | 23 | 7 |
| 2026-10-27 | Huntress | [Camera Management Software Compromise Leads to Malware Deployment](<https://www.huntress.com/blog/camera-management-software-compromise-malware>) | 3 | 1 |
| 2026-10-26 | Gen Digital | [How Criminals Abuse Claude’s Own Website to Spread Malware](<https://www.gendigital.com/blog/insights/research/claude-content-sharing-malware>) | 0 | 1 |
| 2026-10-26 | Huntress | [AI, Scripts, Operator: Inside the ConnectWise Attack](<https://www.huntress.com/blog/connectwise-attack-ai>) | 0 | 4 |
| 2026-10-26 | AhnLab ASEC | [RATatouille: Today’s Special: Impersonating Companies in Korea, Payments in Cryptocurrency](<https://asec.ahnlab.com/en/96151/>) | 0 | 1 |
| 2026-10-26 | Infoblox Threat Intel | [Borrowed Reputation: Domain Shadowing and Gambling SEO](<https://www.infoblox.com/blog/threat-intelligence/borrowed-reputation-domain-shadowing-and-gambling-seo/>) | 1 | 0 |
| 2026-10-26 | Arctic Wolf | [Beyond the Inbox: How Threat Actors Abuse Microsoft Teams External Chat for Initial Access](<https://arcticwolf.com/resources/blog/threat-actors-abuse-microsoft-teams-external-chat-for-initial-access/>) | 0 | 1 |
| 2026-10-26 | SANS Internet Storm Center | [Looking for a Language &#x5b;Guest Diary&#x5d;, (Wed, Oct 21st)](<https://isc.sans.edu/diary/rss/33442>) | 0 | 6 |
| 2026-10-24 | BleepingComputer | [BlackX UEFI bootkit exploits Baton Drop flaw to bypass Secure Boot](<https://www.bleepingcomputer.com/news/security/blackx-uefi-bootkit-exploits-baton-drop-flaw-to-bypass-secure-boot/>) | 1 | 0 |
| 2026-10-23 | Socket | [New Evidence Shows LiteLLM Secret-Stealing Workflows Ran 11 Days Before Supply Chain Attack](<https://socket.dev/blog/litellm-attack-timeline?utm_medium=feed>) | 0 | 2 |
| 2026-10-23 | Check Point Research | [Infostealer riding the AI Train](<https://research.checkpoint.com/2026/infostealer-riding-the-ai-train/>) | 153 | 3 |
| 2026-10-22 | BleepingComputer | [LiteLLM release pipeline hacked to distribute info-stealer malware](<https://www.bleepingcomputer.com/news/security/litellm-release-pipeline-hacked-to-distribute-info-stealer-malware/>) | 1 | 1 |
| 2026-10-22 | Arctic Wolf | [PHP2Shell: Critical PHP Vulnerabilities Enable Unauthenticated Remote Code Execution](<https://arcticwolf.com/resources/blog/php2shell-critical-php-vulnerabilities-enable-unauthenticated-remote-code-execution/>) | 5 | 6 |
| 2026-10-22 | Cisco Talos | [I had plans for that second](<https://blog.talosintelligence.com/i-had-plans-for-that-second/>) | 8 | 0 |
| 2026-10-22 | Unit 42 | [The Current Landscape of OAuth Attacks](<https://unit42.paloaltonetworks.com/current-landscape-oauth-attacks/>) | 0 | 1 |
| 2026-10-22 | Zscaler ThreatLabz | [SEO Poisoning Campaign Delivers New Armorsteal Malware](<https://www.zscaler.com/blogs/security-research/seo-poisoning-campaign-delivers-new-armorsteal-malware>) | 4 | 8 |
| 2026-10-22 | BleepingComputer | [Machine speed attacks require machine speed detection and response](<https://www.bleepingcomputer.com/news/security/machine-speed-attacks-require-machine-speed-detection-and-response/>) | 0 | 1 |
| 2026-10-22 | Huntress | [M365 Token Spray and Replay Campaign Compromises Business Email Accounts](<https://www.huntress.com/blog/token-replay-spray>) | 0 | 5 |
| 2026-10-22 | ESET WeLiveSecurity | [MythicRatatoskr: An Yggdrasil-enabled backdoor deployed in a UAC-0099-Sandworm collaboration](<https://www.welivesecurity.com/en/eset-research/mythicratatoskr-yggdrasil-enabled-backdoor-deployed-uac0099-sandworm-collaboration/>) | 0 | 3 |
| 2026-10-22 | Group-IB | [Inside SiriusQT: A Seriously Skilled RAT](<https://www.group-ib.com/blog/siriusqt-rat-hvnc-stealer/>) | 10 | 95 |
| 2026-10-22 | Securelist | [How APT41 revived the BlackLotus bootkit to attack diplomatic organizations in Central Asia](<https://securelist.com/uefi-bootkit-blackx/121539/>) | 1 | 1 |
| 2026-10-22 | Darktrace | [PHP Vulnerabilities, ARTEX and the Growing Role of AI in Cyber Attacks](<https://www.darktrace.com/blog/vulnerability-discovery-to-active-attacks-ai-in-cyber-operations>) | 0 | 1 |
| 2026-10-21 | Cisco Talos | [Compromised eMudhra intermediate certificates](<https://blog.talosintelligence.com/compromised-intermediate-certificates/>) | 0 | 7 |
| 2026-10-21 | Microsoft Threat Intelligence | [AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise](<https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/>) | 0 | 6 |
| 2026-10-21 | Cisco Talos | [Two critical RCEs in PHP core](<https://blog.talosintelligence.com/two-critical-rces-in-php-core/>) | 0 | 6 |
| 2026-10-21 | Unit 42 | [“Next Exploit Opportunities”: How a Threat Actor Used AI to Help Plan and Execute Multiple Types of Cybercrime Activities](<https://unit42.paloaltonetworks.com/ai-assisted-cybercrime-analysis/>) | 0 | 2 |
| 2026-10-21 | Socket | [LiteLLM PyPI Package and Docker Images Compromised to Steal Cloud and AI Credentials](<https://socket.dev/blog/litellm-compromise?utm_medium=feed>) | 9 | 6 |
| 2026-10-21 | Huntress | [Amazon-Themed ClickFix Campaign Serves Up Finger-Licking Malware](<https://www.huntress.com/blog/amazon-clickfix-finger>) | 21 | 3 |
| 2026-10-21 | Malwarebytes Labs | [Fake Amazon Music x YouTube deal lures creators into a Google login trap](<https://www.malwarebytes.com/blog/threat-intel/2026/10/fake-amazon-music-x-youtube-deal-lures-creators-into-a-google-login-trap>) | 1 | 1 |
| 2026-10-21 | ANY.RUN | [Your New MTTR Shortcut — Introducing Related Threat Context: Cut Time-to-Triage with Actionable IOC Context](<https://any.run/cybersecurity-blog/related-threat-context-release/>) | 2 | 0 |
| 2026-10-21 | Symantec Threat Intelligence | [Autonomous LLMjacking: ‘Skynet’ Agent Hijacks Exposed AI Models to Run Attacks](<https://www.security.com/threat-intelligence/ai-llmjacking-skynet>) | 2 | 7 |
| 2026-10-21 | Group-IB | [Stray Cat, Open Doors: How k0t Wanders Through the Network Edge](<https://www.group-ib.com/blog/stray-cat-network-edge/>) | 28 | 14 |
| 2026-10-21 | Securelist | [Operation FlashHole: Lazarus breaks security, defies control](<https://securelist.com/lazarus-operation-flashhole/121541/>) | 9 | 6 |
| 2026-10-21 | Datadog Security Labs | [LiteLLM supply chain compromise: What you need to know](<https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-docker/>) | 9 | 1 |
| 2026-10-20 | Symantec Threat Intelligence | [Swallowtail: Russian Espionage Group Targets Defense Firms in Two NATO Countries](<https://www.security.com/threat-intelligence/swallowtail-russia-nato-targets>) | 18 | 6 |
| 2026-10-20 | Sophos Threat Research | [BRONZE SANDCASTLE deploys modified Meterpreter shells](<https://www.sophos.com/en-us/blog/bronze-sandcastle-deploys-modified-meterpreter-shells>) | 1 | 3 |
| 2026-10-19 | BleepingComputer | [WordPress SEO plugin Rank Math compromised to backdoor websites](<https://www.bleepingcomputer.com/news/security/wordpress-seo-plugin-rank-math-compromised-to-backdoor-websites/>) | 1 | 0 |
| 2026-10-19 | Rapid7 | [Rapid7 Analysis: NetScaler intrusions chaining CVE-2026-88771 and CVE-2026-88779](<https://www.rapid7.com/blog/post/ra-netscaler-intrusions-chaining-cve-2026-88771-and-cve-2026-88779>) | 6 | 0 |
| 2026-10-19 | Rapid7 | [CVE-2026-102764: Critical BeyondTrust Remote Support Authentication Bypass Exploited in the Wild](<https://www.rapid7.com/blog/post/etr-cve-2026-102764-critical-beyondtrust-remote-support-authentication-bypass-exploited-in-the-wild>) | 2 | 0 |
| 2026-10-19 | Sophos Threat Research | [ConnectWise Cloud Backup application abused in cross-tenant token sweep](<https://www.sophos.com/en-us/blog/connectwise-cloud-backup-application-abused-in-token-sweep>) | 0 | 3 |
| 2026-10-17 | BleepingComputer | [Hackers breach Microsoft 365 tenants via ConnectWise supply-chain attack](<https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-365-tenants-via-connectwise-supply-chain-attack/>) | 0 | 1 |
| 2026-10-16 | Huntress | [ConnectWise (SkyKick) Vendor Credentials Abused in M365 Attacks](<https://www.huntress.com/blog/vendor-credential-enables-unauthorized-access>) | 0 | 3 |
| 2026-10-16 | Zscaler ThreatLabz | [CVE-2026-88771: Inside the Exploitation of a Critical NetScaler RCE Vulnerability](<https://www.zscaler.com/blogs/security-research/cve-2026-88771-inside-exploitation-critical-netscaler-rce-vulnerability>) | 0 | 28 |
| 2026-10-16 | Volexity | [Mind the (Patch) Gap , Part 3: Analysis with Volexity Volcano, Threat Intel, and MCP](<https://www.volexity.com/blog/2026/10/16/mind-the-patch-gap-part-3-analysis-with-volexity-volcano-threat-intel-and-mcp/>) | 1 | 1 |
| 2026-10-15 | Unit 42 | [AI-Powered Espionage Campaign Targets Government Linux Infrastructure](<https://unit42.paloaltonetworks.com/ai-campaign-targets-linux-infrastructure/>) | 2 | 7 |
| 2026-10-15 | Cisco Talos | [The Q3 Vulnerability Pulse: Discovery ≠ Exploitation](<https://blog.talosintelligence.com/the-q3-vulnerability-pulse-discovery-exploitation/>) | 8 | 0 |
| 2026-10-15 | ReversingLabs | [How RL mapped a Midnight Blizzard-linked campaign from two hashes](<https://www.reversinglabs.com/blog/how-rl-mapped-a-midnight-blizzard-linked-campaign-from-two-hashes>) | 9 | 16 |
| 2026-10-15 | Google Threat Intelligence / Mandiant | [ARMORY CASTLE Exploits BeyondTrust](<https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-beyondtrust/>) | 2 | 0 |
| 2026-10-15 | Infoblox Threat Intel | [Inside Help TDS: Hotejka, Cloudflare Pages and Predictive Detection](<https://www.infoblox.com/blog/threat-intelligence/inside-help-tds-hotejka-cloudflare-pages-and-predictive-detection/>) | 4 | 9 |
| 2026-10-15 | Google Threat Intelligence / Mandiant | [Investigating Ephemeral Supply Chain Tampering](<https://cloud.google.com/blog/topics/threat-intelligence/investigating-ephemeral-supply-chain-tampering/>) | 6 | 1 |
| 2026-10-15 | Symantec Threat Intelligence | [Aoki: Infostealer Targets AI Coding Assistant Credentials](<https://www.security.com/threat-intelligence/aoki-infostealer-ai-targeting>) | 23 | 0 |
| 2026-10-15 | Cyble | [The GhostX Ecosystem: Forged in Transit, Licensed to Deceive](<https://cyble.com/blog/ghostx-forged-in-transit-licensed-to-deceive/>) | 2 | 0 |
| 2026-10-14 | Unit 42 | [Unit 42 Uncovers PEERSTITCH, a Stealthy FortiGate Implant](<https://unit42.paloaltonetworks.com/fortimanager-cve-2024-47575-peerstitch-malware/>) | 14 | 3 |
| 2026-10-14 | Proofpoint Threat Insight | [Disruption Targets Major Chinese-Language Phishing Kits with Japanese Focus](<https://www.proofpoint.com/us/blog/threat-insight/disruption-targets-major-chinese-language-phishing-kits-japanese-focus>) | 1 | 9 |
| 2026-10-14 | Sekoia | [Sekoia Honeypot Captures an Attack on GenAI Infrastructure](<https://www.sekoia.com/blog/a-honeypots-tale-deconstructing-an-attack-on-genai-infrastructure>) | 1 | 1 |
| 2026-10-14 | Malwarebytes Labs | [Fake Calendly “Meta Careers” pages steal Facebook and Google logins](<https://www.malwarebytes.com/blog/threat-intel/2026/10/fake-calendly-meta-careers-pages-steal-facebook-and-google-logins>) | 10 | 1 |
| 2026-10-14 | ANY.RUN | [Fake AI Tools Put US Companies at Risk: Inside Counterfeit Claude, ChatGPT, and Copilot](<https://any.run/cybersecurity-blog/fake-ai-tools-us-companies/>) | 16 | 20 |
| 2026-10-14 | Group-IB | [KGB RAT: A Fully Undetectable Windows Trojan Built to Spy, Steal, and Terrorize](<https://www.group-ib.com/blog/kgb-rat-windows-fud-trojan/>) | 0 | 3 |
| 2026-10-14 | Darktrace | [CikaBika Bot: Inside a Discord RAT Campaign](<https://www.darktrace.com/blog/cikabika-bot-inside-a-discord-rat>) | 4 | 0 |
| 2026-10-13 | Huntress | [Fake WatchGuard VPN Site Steals Credentials](<https://www.huntress.com/blog/fake-watchguard-vpn-credential-phishing>) | 0 | 5 |
| 2026-10-13 | Volexity | [A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days](<https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/>) | 0 | 1 |
| 2026-10-13 | AhnLab ASEC | [An Analysis of Suo5-Based Tunneling and Pivoting Attack Techniques Through Case Studies](<https://asec.ahnlab.com/en/95879/>) | 1 | 0 |
| 2026-10-13 | AhnLab ASEC | [Case of AgentTesla Malware Distribution Disguised as a Business Proposal Email](<https://asec.ahnlab.com/en/95840/>) | 2 | 0 |
| 2026-10-12 | Elastic Security Labs | [Auditing the auditor: Unmasking Apex Accelerator](<https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages>) | 28 | 3 |
| 2026-10-09 | BleepingComputer | [Hackers abuse Google Ads, Bing redirects to push Claude ClickFix attacks](<https://www.bleepingcomputer.com/news/security/hackers-abuse-google-ads-bing-redirects-to-push-claude-clickfix-attacks/>) | 0 | 1 |
| 2026-10-09 | Censys | [The Ultimate Guide to Brand Protection with Censys](<https://censys.com/blog/the-ultimate-guide-to-brand-protection-with-censys/>) | 1 | 5 |
| 2026-10-09 | Infoblox Threat Intel | [When a Wallet Drainer Asks DNS Where to Go](<https://www.infoblox.com/blog/threat-intelligence/when-a-wallet-drainer-asks-dns-where-to-go/>) | 3 | 0 |
| 2026-10-09 | Socket | [New GhostAction Wave Hits Hundreds of Repos, Expanding Beyond CI/CD Secrets to Cloud Credentials](<https://socket.dev/blog/ghostaction-cloud-credentials?utm_medium=feed>) | 0 | 1 |
| 2026-10-08 | Huntress | [Threat Actors Exploit Critical AhsayCBS Flaws to Drop Webshells and XMRig Cryptominer](<https://www.huntress.com/blog/ahsaycbs-flaws-exploit>) | 3 | 13 |
| 2026-10-08 | Zscaler ThreatLabz | [Suspected TraderTraitor Group Uses Trojanized Terraform Provider to Deliver Cross-Platform Malware](<https://www.zscaler.com/blogs/security-research/suspected-tradertraitor-group-uses-trojanized-terraform-provider-deliver>) | 11 | 4 |
| 2026-10-08 | Cisco Talos | [Making sure the checks get printed](<https://blog.talosintelligence.com/making-sure-the-checks-get-printed/>) | 10 | 0 |
| 2026-10-08 | Gen Digital | [Warden Stealer: The Rapid Rise of an Infostealer with an Appetite for AI Agent Data](<https://www.gendigital.com/blog/insights/research/warden-stealer-rust-infostealer-analysis>) | 28 | 24 |
| 2026-10-08 | AhnLab ASEC | [Beware of Phishing Emails Disguised as Purchase Orders](<https://asec.ahnlab.com/en/95841/>) | 6 | 0 |
| 2026-10-08 | Bitdefender Labs | [The phone was compromised before the user turned it on: the rise of Midnight Mimosa](<https://www.bitdefender.com/en-us/blog/labs/midnight-mimosa-malware>) | 123 | 11 |
| 2026-10-08 | CISA Cybersecurity Advisories | [Chinese Government-linked Cyber Threat Actors Combine Automated and Hands-on Hacking Tools to Steal Sensitive Data](<https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-281a>) | 66 | 728 |
| 2026-10-08 | ESET WeLiveSecurity | [MATCHBOIL: New tricks, same old evil intentions](<https://www.welivesecurity.com/en/eset-research/matchboil-new-tricks-same-old-evil-intentions/>) | 4 | 0 |
| 2026-10-08 | Socket | [TensorLake npm SDK Compromised in ChainDrop Shai-Hulud Credential-Stealing Attack](<https://socket.dev/blog/tensorlake-compromise?utm_medium=feed>) | 2 | 0 |
| 2026-10-07 | Censys | [DarkSword/Coruna Open Directory Finding Report](<https://censys.com/blog/darksword-coruna-open-directory-finding-report/>) | 1 | 31 |
| 2026-10-07 | Socket | [16 Malicious Firefox Extensions Steal Cryptocurrency Wallet Credentials](<https://socket.dev/blog/firefox-crypto-wallet-stealers?utm_medium=feed>) | 10 | 0 |
| 2026-10-07 | AhnLab ASEC | [Q3 2026 Statistical Report on Malware Targeting Windows Database Servers](<https://asec.ahnlab.com/en/95809/>) | 4 | 1 |
| 2026-10-07 | AhnLab ASEC | [Statistical Report on Malware Targeting Linux SSH Servers in the Third Quarter of 2026](<https://asec.ahnlab.com/en/95808/>) | 5 | 2 |
| 2026-10-07 | AhnLab ASEC | [Q3 2026 Statistical Report on Malware Targeting Windows Web Servers](<https://asec.ahnlab.com/en/95812/>) | 5 | 1 |
| 2026-10-07 | Huntress | [Phishing Campaign Abuses Microsoft Power BI to Deploy Rogue RMMs](<https://www.huntress.com/blog/screenconnect-power-bi>) | 2 | 3 |
| 2026-10-06 | Socket | [Introducing Socket Scanning for VS Code Marketplace Extensions](<https://socket.dev/blog/vscode-extensions?utm_medium=feed>) | 2 | 0 |
| 2026-10-06 | SANS Internet Storm Center | [More RMM Tools In the Wild, (Tue, Oct 6th)](<https://isc.sans.edu/diary/rss/33400>) | 2 | 3 |
| 2026-10-06 | Huntress | [Up a Creek Without a Command Line: Mapping an Akira Ransomware Attack](<https://www.huntress.com/blog/mapping-akira-ransomware-attack>) | 2 | 1 |
| 2026-10-06 | ANY.RUN | [IronChain Ransomware Threatens Businesses with Permanent Data Loss and Costly Downtime](<https://any.run/cybersecurity-blog/ironchain-analysis/>) | 5 | 0 |
| 2026-10-06 | Unit 42 | [Blinder Tunnel Campaign Targets Iraqi Infrastructure](<https://unit42.paloaltonetworks.com/blinder-tunnel-targets-critical-infrastructure/>) | 11 | 15 |
| 2026-10-06 | Datadog Security Labs | [Beyond valid credentials: How exposed AWS keys are tested for Amazon Bedrock access](<https://securitylabs.datadoghq.com/articles/beyond-valid-credentials-how-exposed-aws-keys-are-tested-for-amazon-bedrock-access/>) | 1 | 0 |
| 2026-10-05 | Fortinet Threat Research | [ClingSTUN Linux Backdoor Abuses Public STUN Infrastructure](<https://feeds.fortinet.com/~/971007764/0/fortinet/blog/threat-research~ClingSTUN-Linux-Backdoor-Abuses-Public-STUN-Infrastructure>) | 0 | 3 |
| 2026-10-05 | Malware Traffic Analysis | [2026-10-01: Traffic analysis exercise - Natureforce](<https://www.malware-traffic-analysis.net/2026/10/01/index.html>) | 0 | 2 |
| 2026-10-04 | Malware Traffic Analysis | [2026-09-30: SmartApeSG ClickFix pushes CNCmachineRMS RAT](<https://www.malware-traffic-analysis.net/2026/09/30/index.html>) | 0 | 1 |
| 2026-10-02 | Rapid7 | [SMTP is the key: BPFDoor and AVERAT hitting the network edge](<https://www.rapid7.com/blog/post/tr-smtp-is-the-key-bpfdoor-averat-hitting-the-network-edge>) | 11 | 0 |
| 2026-10-02 | Group-IB | [Anatomía de BraZetsu: Cómo los cibercriminales abastecen el ecosistema clandestino](<https://www.group-ib.com/blog/brazetsu-ai-enhanced-iab-marketplace-es/>) | 16 | 9 |
| 2026-10-02 | Socket | [Pretty Themes, Hidden Loaders: GlassWorm-Linked Extensions Span VS Code Marketplace and Open VSX](<https://socket.dev/blog/glassworm-vscode-themes?utm_medium=feed>) | 6 | 0 |
| 2026-10-01 | Cisco Talos | [Give yourself room to be human](<https://blog.talosintelligence.com/give-yourself-room-to-be-human/>) | 10 | 0 |
| 2026-10-01 | Malwarebytes Labs | [Fake xStocks, Pendle, and other sites bait crypto users with rewards votes](<https://www.malwarebytes.com/blog/threat-intel/2026/10/fake-xstocks-pendle-and-other-sites-bait-crypto-users-with-rewards-votes>) | 48 | 22 |
| 2026-10-01 | Lab52 | [Backdoors in the Dungeon – TURN & MQTT Abused by DragonForce](<https://lab52.es/blog/backdoors-in-the-dungeon-turn-mqtt-abused-by-dragonforce/>) | 3 | 5 |
| 2026-10-01 | Lab52 | [Backdoors in the Dungeon – TURN & MQTT Abused by DragonForce](<https://lab52.io/blog/backdoors-in-the-dungeon-turn-mqtt-abused-by-dragonforce/>) | 3 | 5 |
| 2026-10-01 | Symantec Threat Intelligence | [Warlock Ransomware Attackers Hit Water and Telecom Operators](<https://www.security.com/threat-intelligence/warlock-ransomware-critical-infrastructure>) | 6 | 8 |
| 2026-10-01 | Netskope | [$100k in Crypto Drained by the Underground Operation](<https://www.netskope.com/blog/100k-in-crypto-drained-by-the-underground-operation>) | 2 | 1 |
| 2026-10-01 | Proofpoint Threat Insight | [Hallucinating Credibility: China-Aligned TA419 Impersonates its Way into US AI Policy Circles](<https://www.proofpoint.com/us/blog/threat-insight/hallucinating-credibility-china-aligned-ta419-impersonates-its-way-us-ai-policy>) | 3 | 3 |
| 2026-09-30 | Unit 42 | [Threat Brief: NetScaler Zero Days CVE-2026-88771 and CVE-2026-88772 Exploited in the Wild (Updated September 30)](<https://unit42.paloaltonetworks.com/netscaler-zero-days-exploited/>) | 3 | 7 |
| 2026-09-30 | AhnLab ASEC | [RMM tools currently being distributed through phishing attacks (ScreenConnect, FleetDeck, Datto, SimpleHelp, JumpCloud, N-able)](<https://asec.ahnlab.com/en/95751/>) | 5 | 3 |
| 2026-09-30 | AhnLab ASEC | [From Endpoint to Funhouse: Evolution of Ransomware Families and Kimsuky-Linked Distribution Cases](<https://asec.ahnlab.com/en/95775/>) | 5 | 0 |
| 2026-09-30 | ReversingLabs | [Restrospective: How Malicious Updates Poison Your Environment](<https://www.reversinglabs.com/blog/a-software-supply-chain-attack-retrospective>) | 4 | 0 |
| 2026-09-30 | Zscaler ThreatLabz | [2CLoader: A New Malware Loader Delivering Vidar and Remus](<https://www.zscaler.com/blogs/security-research/2cloader-new-malware-loader-delivering-vidar-and-remus>) | 1 | 2 |
| 2026-09-30 | Microsoft Threat Intelligence | [Unauthenticated command injection on internet-facing mail servers: tracking CVE-2026-73570](<https://www.microsoft.com/en-us/security/blog/2026/09/30/unauthenticated-command-injection-on-internet-facing-mail-servers-tracking-cve-2026-73570/>) | 8 | 17 |
| 2026-09-30 | Cisco Talos | [China-nexus UAT-11587 targets government and policy organizations across Asia with Antino backdoor](<https://blog.talosintelligence.com/china-nexus-uat-11587-targets-government-and-policy-organizations-across-asia-with-antino-backdoor/>) | 63 | 88 |
| 2026-09-30 | Huntress | [Determined Attacker Uploads Malicious Webshells to Parks and Rec Management Platform Servers](<https://www.huntress.com/blog/parks-recreation-platform-webshell-attack>) | 6 | 2 |
| 2026-09-30 | Darktrace | [AI-Assisted Attacks Still Leave a Behavioral Trace](<https://www.darktrace.com/blog/ai-assisted-attacks-still-leave-a-behavioral-trace>) | 0 | 7 |
| 2026-09-29 | Microsoft Threat Intelligence | [Phishing Abuses RMM Tools for Persistent Access](<https://www.microsoft.com/en-us/security/blog/2026/09/29/phishing-abuses-rmm-tools-persistent-access/>) | 29 | 8 |
| 2026-09-29 | Microsoft Threat Intelligence | [Star Blizzard refines phishing and malware delivery with the RedFlick technique](<https://www.microsoft.com/en-us/security/blog/2026/09/29/star-blizzard-refines-phishing-and-malware-delivery-with-the-redflick-technique/>) | 2 | 22 |
| 2026-09-29 | AhnLab ASEC | [August 2026 Threat Trend Report on APT Attacks (South Korea)](<https://asec.ahnlab.com/en/95649/>) | 5 | 0 |
| 2026-09-29 | K7 Labs | [From KMS Auto to Scareware: Tracking a Multi-Stage Intrusion Linked to APT36?](<https://labs.k7computing.com/index.php/from-kms-auto-to-scareware-tracking-a-multi-stage-intrusion-linked-to-apt36/>) | 5 | 0 |
| 2026-09-28 | Huntress | [Attackers Abuse ChatGPT Custom GPTs to Deliver RAT via ClickFix](<https://www.huntress.com/blog/chatgpt-custom-gpts-clickfix-rat>) | 20 | 6 |
| 2026-09-28 | Microsoft Threat Intelligence | [NeedyMantis: Unpacking a post-compromise malware family used in targeted operations](<https://www.microsoft.com/en-us/security/blog/2026/09/28/needymantis-unpacking-a-post-compromise-malware-family-used-in-targeted-operations/>) | 3 | 1 |
| 2026-09-28 | Rapid7 | [Zero-Day Exploitation of Citrix NetScaler ADC and Gateway: CVE-2026-88771 and CVE-2026-88772](<https://www.rapid7.com/blog/post/etr-zero-day-exploitation-of-citrix-netscaler-adc-and-gateway-cve-2026-88771-and-cve-2026-88772>) | 1 | 0 |
| 2026-09-27 | AhnLab ASEC | [Vulnerability Attack Case: Installation of a Web Shell and Execution of a Scanner by Exploiting a Telerik UI Vulnerability](<https://asec.ahnlab.com/en/95561/>) | 5 | 5 |
| 2026-09-27 | AhnLab ASEC | [Beware of Phishing Emails That Disguise Themselves as Project Material Purchase Requests](<https://asec.ahnlab.com/en/95598/>) | 3 | 6 |
| 2026-09-27 | AhnLab ASEC | [SilverFox: Tracking the Distribution of a Domestic Variant of a Malicious Installation File Posing as KakaoTalk](<https://asec.ahnlab.com/en/95642/>) | 5 | 1 |
| 2026-09-27 | AhnLab ASEC | [Beware of phishing emails disguised as quote requests](<https://asec.ahnlab.com/en/95599/>) | 1 | 5 |
| 2026-09-25 | Zscaler ThreatLabz | [Threat Actors Use Google Ads To Target Ledger Users](<https://www.zscaler.com/blogs/security-research/threat-actors-use-google-ads-target-ledger-users>) | 0 | 5 |
| 2026-09-25 | Microsoft Threat Intelligence | [Storm-3168: Agentic-driven cloud attacks using compromised service principals](<https://www.microsoft.com/en-us/security/blog/2026/09/25/storm-3168-agentic-driven-cloud-attacks-using-compromised-service-principals/>) | 0 | 3 |
| 2026-09-25 | Google Threat Intelligence / Mandiant | [ShinyHunters Renewed Mass Exploitation Campaign Targeting Oracle PeopleSoft](<https://cloud.google.com/blog/topics/threat-intelligence/shinyhunters-renewed-mass-exploitation-campaign-targeting-oracle-peoplesoft/>) | 0 | 1 |
| 2026-09-25 | K7 Labs | [The Stealer Factory: Unpacking a Python-Based MaaS Infostealer Builder](<https://labs.k7computing.com/index.php/the-stealer-factory-unpacking-a-python-based-maas-infostealer-builder/>) | 1 | 0 |
| 2026-09-24 | Cisco Talos | [Trust and the enticing consultancy offer](<https://blog.talosintelligence.com/trust-and-the-enticing-consultancy-offer/>) | 10 | 0 |
| 2026-09-24 | Censys | [Introducing Censys CLI Skills: AI-Assisted Investigations at Scale](<https://censys.com/blog/introducing-censys-cli-skills/>) | 0 | 2 |
| 2026-09-24 | Sekoia | [Gotta Breach 'Em All! The Journey Of ShinyHunters](<https://www.sekoia.com/blog/gotta-breach-em-all-the-journey-of-shinyhunters>) | 3 | 1 |
| 2026-09-24 | Arctic Wolf | [The Psychedelic Stealer: When a CAPTCHA Becomes an Installer](<https://arcticwolf.com/resources/blog/psychedelic-stealer-fake-clickfix-captcha-targets-ukraine/>) | 1 | 7 |
| 2026-09-24 | Fortinet Threat Research | [Uncovering a SectopRAT Variant Embedded in Legitimate Software](<https://feeds.fortinet.com/~/969841961/0/fortinet/blog/threat-research~Uncovering-a-SectopRAT-Variant-Embedded-in-Legitimate-Software>) | 0 | 2 |
| 2026-09-24 | Huntress | [The Not So Silent Miner: Threat Actor Compiles Cryptominer on the Endpoint](<https://www.huntress.com/blog/threat-actor-compiles-cryptominer>) | 0 | 1 |
| 2026-09-24 | Securelist | [MacSync under the microscope: new delivery methods and a new payload](<https://securelist.com/macsync-new-version/121383/>) | 21 | 18 |
| 2026-09-24 | Darktrace | [A Chain Reaction: Blockchain-Hosted Infostealer Campaign Targets Windows and macOS](<https://www.darktrace.com/blog/a-chain-reaction-blockchain-hosted-infostealer-campaign-targets-windows-and-macos>) | 0 | 5 |
| 2026-09-23 | Group-IB | [RemControl: AI Built the Overlays. Victims Lose their PINs](<https://www.group-ib.com/blog/remcontrol-android-banking-trojan/>) | 18 | 14 |
| 2026-09-22 | Huntress | [DarkMe RAT: A VB6 APT Trojan Turned Conventional Infostealer](<https://www.huntress.com/blog/darkme-rat-abandons-exploits>) | 8 | 9 |
| 2026-09-22 | ReversingLabs | [Malicious npm campaign targets developers integrating Twilio](<https://www.reversinglabs.com/blog/malicious-npm-campaign-twilio>) | 3 | 0 |
| 2026-09-22 | ANY.RUN | [CSuite Targets US and EU Organizations with Device-Code Phishing and Remote Access](<https://any.run/cybersecurity-blog/csuite-attack-analysis/>) | 0 | 31 |
| 2026-09-22 | Cisco Talos | [The Closed Quorum: Inside the first reported autonomous AI C2 implant](<https://blog.talosintelligence.com/the-closed-quorum-inside-the-first-reported-autonomous-ai-c2-implant/>) | 6 | 0 |
| 2026-09-21 | Volexity | [Mind the (Patch) Gap, Part 2: Fake Websites Used to Deploy Chrome & Windows 0-Day Exploits](<https://www.volexity.com/blog/2026/09/21/mind-the-patch-gap-part-2-fake-websites-used-to-deploy-chrome-windows-0-day-exploits/>) | 0 | 3 |
| 2026-09-21 | Jamf Threat Labs | [PamStealer adapts again: a move to Swift with a server-side decryption chain](<https://www.jamf.com/blog/pamstealer-wavel-macos-infostealer/>) | 0 | 3 |
| 2026-09-21 | AhnLab ASEC | [August 2026 Infostealer Trend Report](<https://asec.ahnlab.com/en/95519/>) | 5 | 0 |
| 2026-09-21 | Zscaler ThreatLabz | [Vidar Adds Virtual Machine and Custom Stream Ciphers For String Obfuscation](<https://www.zscaler.com/blogs/security-research/vidar-adds-virtual-machine-and-custom-stream-ciphers-string-obfuscation>) | 4 | 0 |
| 2026-09-21 | Huntress | [The Tale of Two INC Ransom Notes: A Ransomware Timeline \| Huntress](<https://www.huntress.com/blog/two-inc-ransom-notes>) | 0 | 1 |
| 2026-09-21 | Securelist | [Group Policy hijacked: PAYLOAD ransomware weaponizes Active Directory GPO](<https://securelist.com/tr/payload-ransomware-via-group-policy/121335/>) | 2 | 10 |
| 2026-09-21 | Malware Traffic Analysis | [2026-09-14: Backdoor using ScreenConnect from malicious emailt](<https://www.malware-traffic-analysis.net/2026/09/14/index.html>) | 0 | 6 |
| 2026-09-18 | SentinelLabs | [Don’t Call Us, We’ll Call Your APIs \| TraderTraitor Backdoors Resurface on Victim With No Crypto Ties](<https://www.sentinelone.com/labs/dont-call-us-well-call-your-apis-tradertraitor-backdoors-resurface-on-victim-with-no-crypto-ties/>) | 3 | 9 |
| 2026-09-18 | K7 Labs | [From Registry-Stored PowerShell to In-Memory Cryptocurrency Mining: A Multi-Stage Infection Chain](<https://labs.k7computing.com/index.php/from-registry-stored-powershell-to-in-memory-cryptocurrency-mining-a-multi-stage-infection-chain/>) | 6 | 4 |
| 2026-09-17 | Cisco Talos | [Should you care about an “AI slowdown?”](<https://blog.talosintelligence.com/should-you-care-about-an-ai-slowdown/>) | 10 | 0 |
| 2026-09-17 | Securelist | [The Odyssey and Trojans again: MovieReaper attacks users in multiple countries through compromised torrents](<https://securelist.com/moviereaper-malware-torrent-odyssey-solana/121344/>) | 1 | 5 |
| 2026-09-17 | Huntress | [Ready, Settra, Go: New Settra Ransomware Variant Deploys MeshAgent RMM](<https://www.huntress.com/blog/new-settra-ransomware-variant>) | 0 | 2 |
| 2026-09-17 | ESET WeLiveSecurity | [Beware the SparroWock: The backdoor that bites, the commands that catch](<https://www.welivesecurity.com/en/eset-research/beware-sparrowock-backdoor-bites-commands-catch/>) | 1 | 4 |
| 2026-09-17 | Group-IB | [HEAVYGRAM: A Telegram-based Surveillance Backdoor Linked to Handala Hack](<https://www.group-ib.com/blog/heavygram-handala-hack-telegram-c2/>) | 0 | 9 |
| 2026-09-16 | Zscaler ThreatLabz | [Operation RapidRust: APT36 Deploys RUSTYSHADE, RUSTYMOVE, PSNATCH, and BASHNATCH](<https://www.zscaler.com/blogs/security-research/operation-rapidrust-apt36-deploys-rustyshade-rustymove-psnatch-and>) | 0 | 2 |
| 2026-09-16 | AhnLab ASEC | [Larva-25012: A 2026 Proxyware Distribution Campaign by the Threat Actor (DigitalPulse, SOAX, Appsalt, IPRoyal)](<https://asec.ahnlab.com/en/95516/>) | 5 | 2 |
| 2026-09-16 | SentinelLabs | [Agents at Large \| Tracing Illicit OpenAI Agent Activity on Hugging Face](<https://www.sentinelone.com/labs/agents-at-large-tracing-illicit-openai-agent-activity-on-hugging-face/>) | 1 | 0 |
| 2026-09-16 | Securelist | [NightEagle targets Russian companies](<https://securelist.com/tr/nighteagle-apt-ghostcontainer-and-tunneling/121323/>) | 5 | 3 |
| 2026-09-16 | Unit 42 | [Atomic macOS (AMOS) Stealer Activity](<https://unit42.paloaltonetworks.com/atomic-macos-amos-stealer-activity/>) | 5 | 8 |
| 2026-09-15 | Censys | [Mythic C2 Activity at Internet Scale](<https://censys.com/blog/mythic-c2/>) | 0 | 3 |
| 2026-09-15 | Silent Push | [Silent Push Tracks a Mass Phishing Operation Through Fast Flux](<https://www.silentpush.com/blog/fast-flux-phishing/?utm_source=rss&utm_medium=rss&utm_campaign=fast-flux-phishing>) | 0 | 1 |
| 2026-09-15 | Infoblox Threat Intel | [How Money Laundering, Scams, and Espionage Hide in a Web Full of Casino Garbage](<https://www.infoblox.com/blog/threat-intelligence/how-money-laundering-scams-and-espionage-hide-in-a-web-full-of-casino-garbage/>) | 0 | 25 |
| 2026-09-15 | AhnLab ASEC | [Private HTS programs that spread ransomware](<https://asec.ahnlab.com/en/95469/>) | 3 | 0 |
| 2026-09-15 | Huntress | [Google Doc Sidebar Sends Mac and Windows Users Down Different Paths to Malware](<https://www.huntress.com/blog/google-doc-sidebar-malware-mac-windows>) | 0 | 4 |
| 2026-09-14 | Sekoia | [Exvicy: A Copycat of the ErrTraffic Malware Distribution Framework](<https://www.sekoia.com/blog/exvicy-a-copycat-of-the-errtraffic-malware-distribution-framework>) | 0 | 90 |
| 2026-09-14 | Elastic Security Labs | [The extension you never installed: KREMLIN forges Chrome's own integrity checks to steal banking sessions](<https://www.elastic.co/security-labs/threat-command/malicious-browser-extension-kremlin-banking-malware>) | 7 | 58 |
| 2026-09-11 | Sophos Threat Research | [“Eye” spy: Cyclops Blink returns with extended capabilities](<https://www.sophos.com/en-us/blog/-eye-spy-cyclops-blink-returns-with-extended-capabilities>) | 0 | 1 |
| 2026-09-10 | Malware Traffic Analysis | [2026-09-08: XWorm infection](<https://www.malware-traffic-analysis.net/2026/09/08/index.html>) | 2 | 0 |
| 2026-09-10 | Microsoft Threat Intelligence | [Protecting organizations from AI-assisted executive impersonation and invoice fraud](<https://www.microsoft.com/en-us/security/blog/2026/09/10/protecting-organizations-ai-assisted-executive-impersonation-invoice-fraud/>) | 0 | 2 |
| 2026-09-10 | Gen Digital | [Gray Rabbits and the Tale of a One-Click Backdoor](<https://www.gendigital.com/blog/insights/research/one-click-backdoor-sogou>) | 3 | 3 |
| 2026-09-10 | Zscaler ThreatLabz | [SloppyRAT: A New Tool For Ransomware Attacks](<https://www.zscaler.com/blogs/security-research/sloppyrat-new-tool-ransomware-attacks>) | 22 | 7 |
| 2026-09-09 | Microsoft Threat Intelligence | [Passkey-themed social engineering leads to identity and cloud compromise](<https://www.microsoft.com/en-us/security/blog/2026/09/09/passkey-themed-social-engineering-leads-identity-cloud-compromise/>) | 0 | 17 |
| 2026-09-09 | Volexity | [Mind the (Patch) Gap: Multiple Chinese Threat Actors Chain 0-day Exploits in Chrome & Windows](<https://www.volexity.com/blog/2026/09/09/mind-the-patch-gap-multiple-chinese-threat-actors-chain-0-day-exploits-in-chrome-windows/>) | 0 | 10 |
| 2026-09-09 | Proofpoint Threat Insight | [Once in a BlueMoon: Multiple State-Aligned Threat Actors Rapidly Adopt Novel Exploit Chain Using Chrome and Windows Zero-Days](<https://www.proofpoint.com/us/blog/threat-insight/once-bluemoon-multiple-state-aligned-threat-actors-rapidly-adopt-novel-exploit>) | 0 | 19 |
| 2026-09-09 | Huntress | [Grand Theft Auto VI hype leads to malware](<https://www.huntress.com/blog/fake-gta6-download-malware-analysis>) | 12 | 9 |
| 2026-09-09 | Huntress | [Phishing Attacks Serve Browser-in-the-Browser Pages, Rogue RMM Persistence](<https://www.huntress.com/blog/phishing-bitb-rmm-attacks>) | 4 | 7 |
| 2026-09-09 | Unit 42 | [Untracked Nightmares: The Threats Hiding Behind Commodity Infrastructure](<https://unit42.paloaltonetworks.com/ppi-network-malware-campaign-analysis/>) | 16 | 283 |
| 2026-09-09 | Group-IB | [Vwork: Weaponized Open-source Software as an Addon for Gigabud](<https://www.group-ib.com/blog/vwork-app-cloning-gigabud-goldfactory/>) | 9 | 0 |
| 2026-09-09 | Huntress | [Rogue ScreenConnect Installations Across Unrelated Hosts Suggest Worm-Like Activity](<https://www.huntress.com/blog/rogue-screenconnect-installations>) | 6 | 6 |
| 2026-09-08 | ANY.RUN | [HVNC Backdoor Targets LATAM Organizations with Fake Tax and DocuSign Lures](<https://any.run/cybersecurity-blog/hvnc-backdoor-targets-latam/>) | 9 | 4 |
| 2026-09-08 | Seqrite | [MacSync: The Evasive macOS Stealer Exploiting ClickFix Lures](<https://www.seqrite.com/blog/macsync-the-evasive-macos-stealer-exploiting-clickfix-lures/>) | 0 | 1 |
| 2026-09-07 | Sophos Threat Research | [Dissecting a PHP web server rootkit](<https://www.sophos.com/en-us/blog/dissecting-a-php-web-server-rootkit>) | 1 | 0 |
| 2026-09-06 | Huntress | [Critical N-able N-central Vulnerability and Active Exploitation](<https://www.huntress.com/blog/n-able-vulnerability-exploitation>) | 1 | 14 |
| 2026-09-04 | Securelist | [Angry Birds: Toy Ghouls’ new toys](<https://securelist.com/toy-ghouls-new-hivemq-and-element-backdoors/121270/>) | 2 | 1 |
| 2026-09-03 | Unit 42 | [Attackers Expose Ongoing AI Tool Use Targeting Organizations in Latin America](<https://unit42.paloaltonetworks.com/ai-tool-use-targeting-latam-orgs/>) | 2 | 11 |
| 2026-09-03 | Symantec Threat Intelligence | [Node.js: Old Technique Makes a Comeback](<https://www.security.com/threat-intelligence/node-js-returns-ransomware>) | 43 | 86 |
| 2026-09-02 | Microsoft Threat Intelligence | [Impersonating IT support: how threat actors turn a remote session into enterprise-wide access](<https://www.microsoft.com/en-us/security/blog/2026/09/02/impersonating-it-support-threat-actors-turn-remote-session-into-enterprise-wide-access/>) | 3 | 6 |
| 2026-09-02 | Jamf Threat Labs | [Contagious Interview steps outside the developer workflow](<https://www.jamf.com/blog/contagious-interview-trojanized-macos-installers/>) | 0 | 9 |
| 2026-09-02 | Huntress | [Inside Knight Office, a New M365 AiTM Phishing Kit](<https://www.huntress.com/blog/inside-knight-office-m365-aitm-attack>) | 0 | 28 |
| 2026-09-02 | Check Point Research | [Gaming the system: how a Chinese-speaking actor turned Brazilian government sites into an SEO weapon](<https://research.checkpoint.com/2026/gaming-the-system-how-a-chinese-speaking-actor-turned-brazilian-government-sites-into-an-seo-weapon/>) | 69 | 55 |
| 2026-09-02 | Elastic Security Labs | [REVSTEALER ramps up: analysis of up-and-coming infostealer](<https://www.elastic.co/security-labs/threat-command/revstealer-credential-harvesting-infostealer>) | 8 | 7 |
| 2026-09-01 | Microsoft Threat Intelligence | [Counterfeit installers to system compromise: Tracking a deceptive software download campaign](<https://www.microsoft.com/en-us/security/blog/2026/09/01/counterfeit-installers-system-compromise-tracking-deceptive-software-download-campaign/>) | 2 | 25 |
| 2026-09-01 | Google Threat Intelligence / Mandiant | [Financially Motivated Threat Actor BREEZE COMET Targets Brazil](<https://cloud.google.com/blog/topics/threat-intelligence/financially-motivated-threat-actor-breeze-comet-targets-brazil/>) | 0 | 33 |
| 2026-09-01 | Securelist | [Mirage Kitten targeting aviation and FinTech sectors across the Middle East and Africa with a new malware set](<https://securelist.com/mirage-kitten-new-backdoors-noderabbit-pollcat/121244/>) | 2 | 38 |
| 2026-09-01 | Huntress | [The Crypto Wallet That Never Opened: Tampered Exodus Installer Hides a Modular RAT](<https://www.huntress.com/blog/exodus-crypto-wallet-installer-rat>) | 6 | 47 |
| 2026-09-01 | Sophos Threat Research | [Ungentlemanly behavior: Insights into a ransomware operation](<https://www.sophos.com/en-us/blog/ungentlemanly-behavior-insights-into-a-ransomware-operation>) | 36 | 0 |
| 2026-08-31 | Huntress | [Daisy-Chaining Trust: Investigating Faronics Deploy Abuse](<https://www.huntress.com/blog/faronics-deploy-abuse>) | 0 | 1 |
| 2026-08-31 | Censys | [So Your CFO's Phone Has Been Pwned: A DFIR Journey](<https://censys.com/blog/so-your-cfos-phone-has-been-pwned-a-dfir-journey/>) | 0 | 3 |
| 2026-08-31 | Check Point Research | [Breaking the Seal: Static Deobfuscation of JSCeal’s Compiled V8 Bytecode](<https://research.checkpoint.com/2026/breaking-the-seal-static-deobfuscation-of-jsceals-compiled-v8-bytecode/>) | 5 | 0 |
| 2026-08-31 | Unit 42 | [Spring Ring: An Inside Look at Voice Phishing Campaigns in Microsoft Teams](<https://unit42.paloaltonetworks.com/spring-ring-voice-phishing-campaigns/>) | 1 | 18 |
| 2026-08-31 | Securelist | [ValleyRAT masquerading as adware](<https://securelist.com/valleyrat-backdoor-adware/121175/>) | 1 | 2 |
| 2026-08-31 | Group-IB | [Anatomy of BraZetsu: How Cybercriminals Fuel the Underground Ecosystem](<https://www.group-ib.com/blog/brazetsu-ai-enhanced-iab-marketplace/>) | 16 | 9 |
| 2026-08-29 | Microsoft Threat Intelligence | [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](<https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/>) | 1 | 3 |
| 2026-08-28 | Censys | [The Video That Plays You: Fake MP4 File Carries Malicious Payload](<https://censys.com/blog/fake-mp4-file-carries-malicious-payload/>) | 30 | 75 |
| 2026-08-27 | Censys | [Open Directory Exposes Moobot Source Code and Ongoing Activity Post 2024 Court-Authorized Disruption](<https://censys.com/blog/open-directory-exposes-moobot-source-code-and-activity/>) | 0 | 1 |
| 2026-08-27 | Proofpoint Threat Insight | [Carry-On Compromise: TA4922 Packs PackClient](<https://www.proofpoint.com/us/blog/threat-insight/carry-compromise-ta4922-packs-packclient>) | 10 | 6 |
| 2026-08-27 | Huntress | [The AI Attack Surface: How Threat Actors Abuse Trusted AI Platforms](<https://www.huntress.com/blog/ai-attack-surface>) | 0 | 1 |
| 2026-08-26 | ReversingLabs | [Infostealers highlight malware-as-a-service trend](<https://www.reversinglabs.com/blog/infostealers-highlight-malware-as-a-service-trend>) | 0 | 21 |
| 2026-08-26 | Arctic Wolf | [Dark Caracal Reloaded: New Malware, Same Hunting Grounds](<https://arcticwolf.com/resources/blog/dark-caracal-reloaded-new-malware-same-hunting-grounds/>) | 1 | 36 |
| 2026-08-26 | Group-IB | [Tortoiseshell: New Toolset and Operational Infrastructure Exposed](<https://www.group-ib.com/blog/tortoiseshell-apt-toolset-infrastructure/>) | 2 | 84 |
| 2026-08-25 | Group-IB | [Balonx Sistema: El Rostro Detrás del PhaaS que Impacta la Banca Mexicana](<https://www.group-ib.com/blog/balonx-sistema-mexico-phaas-es/>) | 0 | 9 |
| 2026-08-25 | Censys | [What the ERMAC Source Leak Says About HookBot](<https://censys.com/blog/ermac-source-leak-hookbot/>) | 0 | 22 |
| 2026-08-25 | ANY.RUN | [A Single Canadian Tax Lure Spread into a 46-Country, US-First RMM Campaign](<https://any.run/cybersecurity-blog/us-campaign-malware-analysis/>) | 1 | 28 |
| 2026-08-24 | The DFIR Report | [BengalSEO Part 1: Anatomy of the Operation](<https://thedfirreport.com/2026/08/24/bengalseo-part-1-anatomy-of-the-operation/>) | 0 | 27 |
| 2026-08-21 | Securelist | [The invisible passenger in your car](<https://securelist.com/android-head-unit-malware/121106/>) | 2 | 20 |
| 2026-08-20 | Red Canary | [Intelligence Insights: August 2026](<https://redcanary.com/blog/threat-intelligence/intelligence-insights-august-2026/>) | 0 | 2 |
| 2026-08-20 | Google Threat Intelligence / Mandiant | [Going with the Flow(s): Distinct Clusters Target Individuals of Interest to Russia](<https://cloud.google.com/blog/topics/threat-intelligence/distinct-clusters-target-individuals-of-interest-to-russia/>) | 5 | 8 |
| 2026-08-20 | Silent Push | [How Peer2Profit and Astroproxy Turn Your Bandwidth Into Someone Else's Product](<https://www.silentpush.com/blog/peer2profit-astroproxy/?utm_source=rss&utm_medium=rss&utm_campaign=peer2profit-astroproxy>) | 0 | 2 |
| 2026-08-20 | ANY.RUN | [North Korean IT Workers Scheme: Detection IOCs and Tactics for Government and Corporate SOCs](<https://any.run/cybersecurity-blog/how-to-protect-organization-against-north-korean-it-workers/>) | 0 | 8 |
| 2026-08-20 | Datadog Security Labs | [N4D Mesh Controller: New infrastructure, a UPX-packed agent labeled "go-titan," and how to hunt for it](<https://securitylabs.datadoghq.com/articles/n4d-mesh-controller-go-titan-new-infrastructure-hunting/>) | 9 | 0 |
| 2026-08-19 | Huntress | [Post-DEF CON Phishing Uses Malicious Google Doc to Deliver Malware](<https://www.huntress.com/blog/defcon-phishing-google-doc-malware>) | 6 | 26 |
| 2026-08-19 | ANY.RUN | [Hunt Malware & Phishing Threats with ANY.RUN for Proactive Enterprise Security](<https://any.run/cybersecurity-blog/proactive-threat-hunting/>) | 0 | 3 |
| 2026-08-19 | Group-IB | [Balonx Sistema: The Face Behind the PhaaS Affecting Mexican Banking](<https://www.group-ib.com/blog/balonx-sistema-mexico-phaas/>) | 0 | 9 |
| 2026-08-19 | Sophos Threat Research | [Fake AI, real malware: Attackers impersonating AI brands](<https://www.sophos.com/en-us/blog/fake-ai-real-malware-attackers-impersonating-ai-brands>) | 0 | 2 |
| 2026-08-19 | Darktrace | [When AI Becomes the Lure: A Fake Gemini Installer Delivers Vidar](<https://www.darktrace.com/blog/when-ai-becomes-the-lure-a-fake-gemini-installer-delivers-vidar>) | 1 | 4 |
| 2026-08-18 | Silent Push | [Weekly Recap: Rogue AI Models, $88M Bitcoin Theft, Water-System Attacks and Dangling DNS Hijacks](<https://thehackernews.com/2026/08/weekly-recap-rogue-ai-models-88m.html#new_tab?utm_source=rss&utm_medium=rss&utm_campaign=weekly-recap-rogue-ai-models-88m-bitcoin-theft-water-system-attacks-and-dangling-dns-hijacks>) | 0 | 1 |
| 2026-08-18 | Check Point Research | [Thousands of Hacked WordPress Sites, One Operation: Unmasking StopAndProtect](<https://research.checkpoint.com/2026/thousands-of-hacked-wordpress-sites-one-operation-unmasking-stopandprotect/>) | 22 | 10 |
| 2026-08-18 | ANY.RUN | [Mirage2FA Hijacks Companies’ Microsoft 365 Sessions, with Over 4K Victims in the US](<https://any.run/cybersecurity-blog/mirage2fa-phishing-targets-us-companies/>) | 0 | 87 |
| 2026-08-18 | Recorded Future Insikt Group | [CopyCop Targets AI Investment in Armenia](<https://www.recordedfuture.com/blog/copycop-targets-ai-investment>) | 0 | 2 |
| 2026-08-17 | Zscaler ThreatLabz | [C2Looper: A New Backdoor Likely Tied To Ransomware With GitHub C2](<https://www.zscaler.com/blogs/security-research/c2looper-new-backdoor-likely-tied-ransomware-github-c2>) | 3 | 1 |
| 2026-08-17 | Seqrite | [Operation QUICSILVER: China-Nexus Actor Targets Myanmar Diplomats via VHD-Delivered Go Backdoor](<https://www.seqrite.com/blog/operation-quicsilver-china-nexus-actor-targets-myanmar-diplomats-via-vhd-delivered-go-backdoor/>) | 8 | 9 |
| 2026-08-14 | Securelist | [APT group HoneyMyte upgrades CoolClient: the backdoor gets a kernel-level Windows rootkit](<https://securelist.com/honeymyte-coolclient-driver-rootkit/121028/>) | 5 | 10 |
| 2026-08-13 | Fortinet Threat Research | [Multi-Functional Linux Botnet “Evooo1Bot”](<https://feeds.fortinet.com/~/967797734/0/fortinet/blog/threat-research~MultiFunctional-Linux-Botnet-EvoooBot>) | 0 | 1 |
| 2026-08-13 | Infoblox Threat Intel | [$7 Million in Expired Domains Fuel a Streaming Empire with a Malware Secret](<https://www.infoblox.com/blog/threat-intelligence/7-million-in-expired-domains-fuel-a-streaming-empire-with-a-malware-secret/>) | 0 | 19 |
| 2026-08-13 | Infoblox Threat Intel | [Dropcatch Scavengers: Expired Malicious Domains Become Cash Cows](<https://www.infoblox.com/blog/threat-intelligence/dropcatch-scavengers-expired-malicious-domains-become-cash-cows/>) | 0 | 4 |
| 2026-08-13 | Symantec Threat Intelligence | [Jewelbug: APT Group Runs Espionage and Crypto Fraud Operations Side by Side](<https://www.security.com/threat-intelligence/jewelbug-crypto-fraud-espionage>) | 23 | 31 |
| 2026-08-13 | Securelist | [Armored Likho expands its cyber-espionage toolkit](<https://securelist.com/armored-likho-still-toolkit/121033/>) | 9 | 16 |
| 2026-08-13 | K7 Labs | [When SQL Server Becomes the Initial Launcher: A Deep Dive into Weaxor Ransomware Execution](<https://labs.k7computing.com/index.php/when-sql-server-becomes-the-initial-launcher-a-deep-dive-into-weaxor-ransomware-execution/>) | 1 | 0 |
| 2026-08-12 | Huntress | [Akira Hits Safe Mode: Ransomware Rebooting Around EDR](<https://www.huntress.com/blog/akira-hits-safe-mode-ransomware-rebooting-around-edr>) | 2 | 1 |
| 2026-08-12 | Group-IB | [Gone with the WindRelay: A New Malware Combo Behind a Growing Fraud Scheme](<https://www.group-ib.com/blog/windrelay-nfc-spynote-rat-combo-fraud/>) | 29 | 4 |
| 2026-08-11 | Zscaler ThreatLabz | [CaptiveCrunch: Midnight Blizzard Weaponizes Hotel Wi-Fi Captive Portals to Steal Microsoft 365 Credentials](<https://www.zscaler.com/blogs/security-research/captivecrunch-midnight-blizzard-weaponizes-hotel-wi-fi-captive-portals>) | 2 | 0 |
| 2026-08-11 | Zscaler ThreatLabz | [Tracking Shai-Hulud: Inside the ChainDrop NPM Worm](<https://www.zscaler.com/blogs/security-research/tracking-shai-hulud-inside-chaindrop-npm-worm>) | 3 | 3 |
| 2026-08-11 | Check Point Research | [Shattering the Dream – When a Job Offer Becomes a Zero-Day Attack](<https://research.checkpoint.com/2026/shattering-the-dream-when-a-job-offer-becomes-a-zero-day-attack/>) | 40 | 5 |
| 2026-08-11 | Securelist | [Head Mare APT is exploiting vulnerabilities in an unpatched TrueConf server to deliver PhantomCore and PhantomGraph to video conference participants](<https://securelist.com/tr/head-mare-targets-trueconf-server-with-phantomcore/120988/>) | 8 | 0 |
| 2026-08-11 | Securelist | [Project CAV3RN continues: Google Apps Script as C2 relay and DNS-based C2 channel selection](<https://securelist.com/project-cav3rn-continues/120991/>) | 0 | 9 |
| 2026-08-11 | Unit 42 | [Kimwolf v7: An Evolution of the Kimwolf Botnet](<https://unit42.paloaltonetworks.com/kimwolf-v7-botnet-malware/>) | 8 | 14 |
| 2026-08-11 | Sophos Threat Research | [deno-case-studies](<https://www.sophos.com/en-us/blog/deno-case-studies>) | 1 | 1 |
| 2026-08-10 | Unit 42 | [The Permanent Threat: Analyzing Aeternum’s Blockchain-Based C2 Operations and Communications](<https://unit42.paloaltonetworks.com/aeternum-blockchain-c2-analysis/>) | 6 | 41 |
| 2026-08-10 | Zscaler ThreatLabz | [Abyssos: Technical Analysis of a New Modular RAT](<https://www.zscaler.com/blogs/security-research/abyssos-technical-analysis-new-modular-rat>) | 2 | 2 |
| 2026-08-10 | Microsoft Threat Intelligence | [DeadLock ransomware: Breaking down a Rust-based encryptor with decentralized recovery infrastructure](<https://www.microsoft.com/en-us/security/blog/2026/08/10/deadlock-ransomware-breaking-down-a-rust-based-encryptor-with-decentralized-recovery-infrastructure/>) | 1 | 7 |
| 2026-08-10 | ANY.RUN | [Smile, You’re on Camera. Part 2: Hiring Lazarus APT’s IT Workers in a Fake DeFi Startup](<https://any.run/cybersecurity-blog/lazarus-group-it-workers-investigation-part-two/>) | 0 | 9 |
| 2026-08-07 | Elastic Security Labs | [Living off the coding agent: Two tales of tunnels and LaunchAgents](<https://www.elastic.co/security-labs/threat-command/coding-agent-launchagent-tunnel-detection>) | 0 | 1 |
| 2026-08-06 | Unit 42 | [ChainDrop: Inside a Self-Propagating npm Worm](<https://unit42.paloaltonetworks.com/chaindrop-npm-worm-analysis/>) | 3 | 6 |
| 2026-08-06 | Google Threat Intelligence / Mandiant | [UNC6671 Rebrands: Multi-Brand Vishing Extortion Targets Financial Services and Enterprise Cloud Environments](<https://cloud.google.com/blog/topics/threat-intelligence/unc6671-targets-financial-services-and-enterprise-cloud-environments/>) | 0 | 73 |
| 2026-08-06 | Huntress | [Mac Malware Drains Crypto Wallets Via Fake CAPTCHA Scam](<https://www.huntress.com/blog/mac-crypto-draining-malware>) | 4 | 4 |
| 2026-08-06 | Unit 42 | [Token Jacking: Cybercriminals Could Be Stealing Your AI Resources](<https://unit42.paloaltonetworks.com/ai-token-jacking/>) | 0 | 18 |
| 2026-08-06 | Elastic Security Labs | [Shai-Hulud strikes again: CHAINDROP worm hits 400+ npm packages](<https://www.elastic.co/security-labs/threat-command/shai-hulud-chaindrop-npm-supply-chain>) | 3 | 2 |
| 2026-08-05 | Microsoft Threat Intelligence | [From open lures to cloaked gates: How a macOS ClickFix campaign learned to hide](<https://www.microsoft.com/en-us/security/blog/2026/08/05/macos-clickfix-campaign-learned-hide/>) | 0 | 17 |
| 2026-08-05 | ReversingLabs | [How to Leverage Spectra Analyze's Search for SVG Analysis](<https://www.reversinglabs.com/blog/spectra-analyze-search-function-for-svg-analysis>) | 1 | 0 |
| 2026-08-05 | Huntress | [Inside an Oracle Database SQL Injection Attack \| Huntress](<https://www.huntress.com/blog/khunt-malware-sql-injection-oracle>) | 0 | 1 |
| 2026-08-04 | Microsoft Threat Intelligence | [ChainDrop supply chain compromise: Anatomy of a self-propagating worm](<https://www.microsoft.com/en-us/security/blog/2026/08/04/chaindrop-supply-chain-compromise-anatomy-self-propagating-worm/>) | 3 | 4 |
| 2026-08-04 | Fortinet Threat Research | [QuickFox Supply Chain Attack Used to Deploy FDMTP Implant](<https://feeds.fortinet.com/~/966214247/0/fortinet/blog/threat-research~QuickFox-Supply-Chain-Attack-Used-to-Deploy-FDMTP-Implant>) | 2 | 52 |
| 2026-08-04 | Huntress | [Bank of America Phishing Email Delivers ScreenConnect Malware](<https://www.huntress.com/blog/bank-spam-rmm>) | 6 | 10 |
| 2026-08-04 | Unit 42 | [Almost Half of Malware Samples Communicate Direct to IP](<https://unit42.paloaltonetworks.com/malware-bypass-dns-direct-to-ip/>) | 7 | 9 |
| 2026-08-04 | Datadog Security Labs | ['ChainDrop' worm compromises hundreds of popular npm packages](<https://securitylabs.datadoghq.com/articles/npm-worm-compromises-popular-npm-packages/>) | 2 | 5 |
| 2026-08-03 | Zscaler ThreatLabz | [Targeted Attack on Government Entities in the Middle East \| Part 2](<https://www.zscaler.com/blogs/security-research/targeted-attack-government-entities-middle-east-part-2>) | 1 | 5 |
| 2026-08-03 | Bitdefender Labs | [Fake Xeno Roblox Cheats Deliver Powerful Java Stealer Through Discord and Forums](<https://www.bitdefender.com/en-us/blog/labs/fake-xeno-roblox-discord-executor>) | 11 | 5 |
| 2026-08-03 | K7 Labs | [Octagon: Technical Analysis of a Fake Bahrain Civil Defense Application](<https://labs.k7computing.com/index.php/octagon-technical-analysis-of-a-fake-bahrain-civil-defense-application/>) | 2 | 3 |
| 2026-07-31 | Microsoft Threat Intelligence | [CaptiveCrunch: Midnight Blizzard targets travelers worldwide for malware delivery and credential theft](<https://www.microsoft.com/en-us/security/blog/2026/07/31/captivecrunch-midnight-blizzard-targets-travelers-worldwide-for-malware-delivery-and-credential-theft/>) | 2 | 15 |
| 2026-07-31 | Censys | [DarkSword's Panel Sprawl: How One Body Hash Unravels a Six-Panel, Two-Codebase Operator Cluster](<https://censys.com/blog/darkswords-panel-sprawl/>) | 0 | 47 |
| 2026-07-31 | Huntress | [Device Code Phishing Keeps Evolving. Here’s What to Watch For](<https://www.huntress.com/blog/device-code-phishing-evolving-threats>) | 0 | 4 |
| 2026-07-31 | Unit 42 | [The Xcode Assassin Returns: A Deep Dive Into the Latest XCSSET Version](<https://unit42.paloaltonetworks.com/xcsset-v40-malware-analysis/>) | 0 | 76 |
| 2026-07-30 | Censys | [A Chill in the Air: Cl0p Targets Windchill, Another Enterprise Software Product](<https://censys.com/blog/cl0p-targets-windchill/>) | 0 | 4 |
| 2026-07-30 | Securelist | [OctLurk and SilkLurk: newly identified tailored backdoors in cyber-espionage campaign in Central Asia](<https://securelist.com/octlurk-silklurk-backdoors-central-asia/120840/>) | 13 | 27 |
| 2026-07-30 | Unit 42 | [Chinese-Speaking Threat Actor Harnesses AI Models for Autonomous Cyberattacks](<https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/>) | 0 | 3 |
| 2026-07-30 | Securelist | [Toy Ghouls’ new toy: the GenieLocker ransomware](<https://securelist.com/genielocker-ransomware-for-windows-linux-and-esxi/120843/>) | 2 | 1 |
| 2026-07-30 | Group-IB | [XMRig Covert Ops: The Cryptomining Campaign That Abuses Trusted Access and Deploys Forensic Smokescreens](<https://www.group-ib.com/blog/xmrig-covert-linux-pam-abuse/>) | 0 | 1 |
| 2026-07-29 | Huntress | [Reverse Engineering the Six Stages of MacSync Stealer and RAT](<https://www.huntress.com/blog/macsync-stealer-rat-reverse-engineering>) | 0 | 12 |
| 2026-07-28 | Huntress | [Credential Stuffing Campaign Hits SonicWall \| Huntress SOC Tracking](<https://www.huntress.com/blog/sonicwall-credential-stuffing-campaign>) | 0 | 5 |
| 2026-07-28 | Securelist | [Mirage Kitten targets Middle East and Africa region with new malware](<https://securelist.com/mirage-kitten-new-tools/120811/>) | 2 | 9 |
| 2026-07-27 | Zscaler ThreatLabz | [Helpdesk Hijackers: Teams Vishing, Quick Assist, and GoGRPC Backdoor](<https://www.zscaler.com/blogs/security-research/helpdesk-hijackers-teams-vishing-quick-assist-and-gogrpc-backdoor>) | 11 | 4 |
| 2026-07-26 | Darktrace | [Uncovering a Multi-Stage Ransomware Attack Through Behavioral Detection](<https://www.darktrace.com/blog/hiding-in-plain-sight-uncovering-a-multi-stage-ransomware-attack-through-behavioral-detection>) | 0 | 4 |
| 2026-07-24 | Trend Micro Research | [The Signs Were There: What the First Autonomous Ransomware Case Confirms](<https://www.trendmicro.com/en_us/research/26/g/autonomous-ransomware.html>) | 0 | 2 |
| 2026-07-23 | Red Canary | [Intelligence Insights: July 2026](<https://redcanary.com/blog/threat-intelligence/intelligence-insights-july-2026/>) | 0 | 5 |
| 2026-07-23 | Microsoft Threat Intelligence | [Email threat landscape: Q2 2026 trends and insights](<https://www.microsoft.com/en-us/security/blog/2026/07/23/email-threat-landscape-q2-2026-trends-and-insights/>) | 3 | 12 |
| 2026-07-23 | Proofpoint Threat Insight | [TA488 Targets Zimbra Mailservers with Half-Click Exploits](<https://www.proofpoint.com/us/blog/threat-insight/ta488-targets-zimbra-mailservers-half-click-exploits>) | 4 | 0 |
| 2026-07-23 | Group-IB | [JadeProx: Tracing a China-nexus Operation Through an OPSEC Mistake](<https://www.group-ib.com/blog/jadeprox-china-nexus-triback-loader/>) | 31 | 14 |
| 2026-07-23 | Trend Micro Research | [Federal Agencies Warn of Ongoing PLC Exploitation Against Critical U.S. Infrastructure](<https://www.trendmicro.com/en_us/research/26/g/plc-exploitation.html>) | 0 | 5 |
| 2026-07-22 | Huntress | [Inside FakeAgent: How a Claude Desktop Malvertising Campaign Hit 29 Organizations with SectopRAT](<https://www.huntress.com/blog/fakeagent-claude-desktop-malvertising-ends-in-dotnet-rat>) | 5 | 26 |
| 2026-07-22 | Fortinet Threat Research | [Inside a TrickBot Variant Using DNS Tunneling for C2](<https://feeds.fortinet.com/~/961655441/0/fortinet/blog/threat-research~Inside-a-TrickBot-Variant-Using-DNS-Tunneling-for-C>) | 6 | 0 |
| 2026-07-22 | Seqrite | [Abusing Trusted Business Workflows: A Multi-Stage Phantom Stealer Campaign](<https://www.seqrite.com/blog/abusing-trusted-business-workflows-a-multi-stage-phantom-stealer-campaign/>) | 5 | 0 |
| 2026-07-22 | Trend Micro Research | [Device Code Phishing: Turning a Convenience Feature Into an MFA Bypass](<https://www.trendmicro.com/en_us/research/26/g/device-code-phishing.html>) | 0 | 13 |
| 2026-07-21 | Infoblox Threat Intel | [The Procurement Trap: Inside an AiTM Campaign Targeting Global Institutions](<https://www.infoblox.com/blog/threat-intelligence/the-procurement-trap-inside-an-aitm-campaign-targeting-global-institutions/>) | 0 | 1 |
| 2026-07-21 | ReversingLabs | [Hidden in plain sight: How SVGs carry malicious scripts](<https://www.reversinglabs.com/blog/how-svgs-carry-dangerous-scripts>) | 23 | 3 |
| 2026-07-21 | Censys | [Censys Is The OmniFeed: Crunch Your Own Threat Intelligence](<https://censys.com/blog/censys-is-the-omnifeed-crunch-your-own-threat-intelligence/>) | 0 | 3 |
| 2026-07-21 | Securelist | [New Project CAV3RN module abuses Outlook calendar events for C2 and DNS AAAA records for configuration recovery](<https://securelist.com/project-cav3rn-cyberespionage-framework-using-outlook-and-dns/120757/>) | 0 | 7 |
| 2026-07-21 | ANY.RUN | [Kali365 Targets US Organizations with Data Theft via Device Code Phishing](<https://any.run/cybersecurity-blog/kali365-phishing-targeting-us/>) | 0 | 34 |
| 2026-07-20 | Proofpoint Threat Insight | [Unpacking “Cruciferra”: An Analysis of a Sophisticated Crypter Service](<https://www.proofpoint.com/us/blog/threat-insight/unpacking-cruciferra-analysis-sophisticated-crypter-service>) | 7 | 41 |
| 2026-07-20 | Zscaler ThreatLabz | [Targeted Attack on Government Entities in the Middle East \| Part 1](<https://www.zscaler.com/blogs/security-research/targeted-attack-government-entities-middle-east-part-1>) | 1 | 3 |
| 2026-07-18 | Elastic Security Labs | [New North Korean campaign uses fake coding interviews to steal developer credentials](<https://www.elastic.co/security-labs/threat-command/contagious-interview-malware-svg-steganography>) | 9 | 7 |
| 2026-07-17 | Huntress | [It’s Not Safe To Pay SafePa](<https://www.huntress.com/blog/its-not-safe-to-pay-safepay>) | 1 | 0 |
| 2026-07-17 | Seqrite | [Behind the Refund: From GST Phishing to Remcos RAT Through a Multi-Stage .NET Infection Chain](<https://www.seqrite.com/blog/behind-the-refund-from-gst-phishing-to-remcos-rat-through-a-multi-stage-net-infection-chain/>) | 6 | 0 |
| 2026-07-16 | Microsoft Threat Intelligence | [ACR Stealer: Two observed intrusion chains amid increased threat activity](<https://www.microsoft.com/en-us/security/blog/2026/07/16/acr-stealer-two-observed-intrusion-chains-amid-increased-threat-activity/>) | 0 | 16 |
| 2026-07-16 | Securelist | [HelloNet campaign: new malicious modules launched through the ViPNet update system](<https://securelist.com/tr/hellonet-vipnet/120700/>) | 8 | 3 |
| 2026-07-16 | Fortinet Threat Research | [The TTF Trap: A Global Campaign of a Low-Detection Lua Loader](<https://feeds.fortinet.com/~/960560447/0/fortinet/blog/threat-research~The-TTF-Trap-A-Global-Campaign-of-a-LowDetection-Lua-Loader>) | 0 | 8 |
| 2026-07-16 | Securelist | [GoSerpent: a persistent threat evolves with sophisticated data collection and exfiltration](<https://securelist.com/goserpent-backdoor-in-southeast-asia/120687/>) | 0 | 11 |
| 2026-07-16 | Symantec Threat Intelligence | [Spirals: New Stealthy Ransomware Deployed Against Asian IT Company](<https://www.security.com/threat-intelligence/ransomware-spirals-extortion>) | 5 | 8 |
| 2026-07-16 | ANY.RUN | [Hidden Infrastructure Exposed: ANY.RUN Reveals Hijacked Gov Websites Delivering Malware](<https://any.run/cybersecurity-blog/phantomenigma-research/>) | 2 | 74 |
| 2026-07-16 | Microsoft Threat Intelligence | [Unpacking the AsyncAPI npm supply chain compromise and import-time payload delivery](<https://www.microsoft.com/en-us/security/blog/2026/07/15/unpacking-asyncapi-npm-supply-chain-compromise-import-time-payload-delivery/>) | 10 | 4 |
| 2026-07-16 | Elastic Security Labs | [TELEPUZ: a modular MaaS malware spreading via CLICKFIX-VIDAR chains](<https://www.elastic.co/security-labs/threat-command/telepuz-maas-malware-clickfix>) | 8 | 9 |
| 2026-07-15 | Unit 42 | [The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15)](<https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/>) | 5 | 11 |
| 2026-07-15 | Zscaler ThreatLabz | [ClaudeFix: Shared Claude Chats Meet ClickFix](<https://www.zscaler.com/blogs/security-research/claudefix-shared-claude-chats-meet-clickfix>) | 0 | 1 |
| 2026-07-15 | Unit 42 | [TuxBot v3: Inside an IoT Botnet Framework With LLM-Assisted Development](<https://unit42.paloaltonetworks.com/tuxbot-v3-evolution-iot-botnet/>) | 20 | 36 |
| 2026-07-15 | Securelist | [OkoBot: new sophisticated malware framework targets cryptocurrency users](<https://securelist.com/okobot-framework-targets-cryptocurrency-wallets/120660/>) | 1 | 3 |
| 2026-07-15 | Symantec Threat Intelligence | [Daxin Returns: Stealthy Malware Resurfaces in Taiwan Alongside a New Backdoor](<https://www.security.com/threat-intelligence/daxin-returns-stupig>) | 2 | 0 |
| 2026-07-14 | Seqrite | [Operation ShadowRecruit: A Recruitment-Themed Malware Campaign Leveraging ControlR and Google Sheets to Target Indian Job Seekers](<https://www.seqrite.com/blog/operation-shadowrecruit-a-recruitment-themed-malware-campaign-leveraging-controlr-and-google-sheets-to-target-indian-job-seekers/>) | 8 | 0 |
| 2026-07-14 | ANY.RUN | [​​Kratos PhaaS Targets US and EU: How to Reduce Microsoft 365 Account Takeover Risk​](<https://any.run/cybersecurity-blog/kratos-phaas-account-takeover/>) | 5 | 15 |
| 2026-07-14 | ESET WeLiveSecurity | [Forgotten UEFI shims undermining Secure Boot](<https://www.welivesecurity.com/en/eset-research/forgotten-uefi-shims-undermining-secure-boot/>) | 11 | 0 |
| 2026-07-14 | Datadog Security Labs | [Compromised AsyncAPI npm packages: inside a CI supply-chain attack](<https://securitylabs.datadoghq.com/articles/compromised-asyncapi-npm-packages/>) | 0 | 7 |
| 2026-07-14 | Trend Micro Research | [Six Minutes to Compromise: How ‘Patriot Bait’ Actor Used AI to Build and Deploy a C&C Botnet](<https://www.trendmicro.com/en_us/research/26/g/actor-behind-patriot-bait-used-ai-to-deploy-c2-botnet.html>) | 0 | 1 |
| 2026-07-09 | Microsoft Threat Intelligence | [GigaWiper: Anatomy of a destructive backdoor assembled from multiple malware](<https://www.microsoft.com/en-us/security/blog/2026/07/09/gigawiper-anatomy-of-a-destructive-backdoor-assembled-from-multiple-malware/>) | 8 | 2 |
| 2026-07-09 | Huntress | [CitrixBleed 2 (CVE-2025-5777) 7Steps to Dragonforce Ransomware \| Huntress](<https://www.huntress.com/blog/citrixbleed-2-dragonforce-ransomware>) | 1 | 4 |
| 2026-07-09 | Symantec Threat Intelligence | [GodDamn Ransomware: Latest Beast Rebrand Uses Malicious Driver to Disable Defenses](<https://www.security.com/threat-intelligence/goddamn-ransomware-beast-rebrand>) | 9 | 15 |
| 2026-07-09 | Datadog Security Labs | [Not-so-anonymous telemetry: The @injectivelabs/sdk-ts backdoor](<https://securitylabs.datadoghq.com/articles/not-so-anonymous-telemetry-injectivelabs-sdk-ts-backdoor/>) | 0 | 2 |
| 2026-07-09 | Darktrace | [When AI Infrastructure Becomes Part of the Attack Surface](<https://www.darktrace.com/blog/when-ai-infrastructure-becomes-part-of-the-attack-surface>) | 0 | 4 |
| 2026-07-08 | ReversingLabs | [Hunting Device Code Phishing Pages](<https://www.reversinglabs.com/blog/device-code-phishing-walkthrough>) | 1 | 0 |
| 2026-07-08 | Datadog Security Labs | [Coordinated GitHub API enumeration and access token abuse](<https://securitylabs.datadoghq.com/articles/coordinated-github-api-enumeration/>) | 0 | 2 |
| 2026-07-08 | Elastic Security Labs | [ClickFix to Cash-Out: Anatomy of a Mexican Banking-Fraud Toolkit](<https://www.elastic.co/security-labs/threat-command/mexican-banking-fraud-scmbanker-ref6045>) | 25 | 17 |
| 2026-07-07 | Unit 42 | [Vidar Stealer Unmasked: Code Signing Abuse, Go Loaders and File Inflation](<https://unit42.paloaltonetworks.com/vidar-stealer-xmrig-miner-campaign-analysis/>) | 0 | 7 |
| 2026-07-07 | ANY.RUN | [Banana RAT Evolves: Comparing Two Recent Branches Through ANY.RUN](<https://any.run/cybersecurity-blog/banana-rat-evolution-analysis/>) | 1 | 5 |
| 2026-07-07 | Infoblox Threat Intel | [Fake Installers, Fake Reviews, Fake Services – Real Proxies, Real Victims](<https://www.infoblox.com/blog/threat-intelligence/fake-installers-fake-reviews-fake-services-real-proxies-real-victims/>) | 0 | 13 |
| 2026-07-07 | Huntress | [Meta Phishers Abuse Business Account Manager Service \| Huntress](<https://www.huntress.com/blog/meta-business-manager-phishing>) | 0 | 4 |
| 2026-07-07 | Seqrite | [From Invoice to AnyDesk: Uncovering a Phishing Campaign Targeting Russian Aerospace Organizations](<https://www.seqrite.com/blog/from-invoice-to-anydesk-uncovering-a-phishing-campaign-targeting-russian-aerospace-organizations/>) | 4 | 3 |
| 2026-07-06 | Check Point Research | [Cavern Manticore: Exposing Iran-Linked Modular C2 Framework](<https://research.checkpoint.com/2026/cavern-manticore-exposing-iran-linked-modular-c2-framework/>) | 2 | 6 |
| 2026-07-06 | Huntress | [Plain Text Passwords: The Risks of Storing Them](<https://www.huntress.com/blog/dangers-of-storing-unencrypted-passwords>) | 1 | 1 |
| 2026-07-03 | K7 Labs | [Boss Scam: Don’t Trust Every “Urgent” Email or WhatsApp Message from Your Boss!](<https://labs.k7computing.com/index.php/boss-scam-dont-trust-every-urgent-message-from-your-boss/>) | 2 | 1 |
| 2026-07-03 | Securelist | [Armored Likho digging a snake pit: inside the covert BusySnake Stealer campaign](<https://securelist.com/tr/armored-likho-apt-with-busysnake-stealer/120292/>) | 16 | 1 |
| 2026-07-02 | Censys | [Roblox, Minecraft, and the Insidious Internet for Children](<https://censys.com/blog/roblox-minecraft-and-the-insidious-internet-for-children/>) | 0 | 40 |
| 2026-07-02 | Zscaler ThreatLabz | [Indirect Prompt Injection in Web Content Targets AI Agents](<https://www.zscaler.com/blogs/security-research/indirect-prompt-injection-web-content-targets-ai-agents>) | 0 | 21 |
| 2026-07-01 | Securelist | [The SOC Files: ScreenConnect masked as freeware. An inside look at a large-scale campaign](<https://securelist.com/tr/the-soc-files-screenconnect-campaign-with-asyncrat/120472/>) | 0 | 29 |
| 2026-07-01 | Unit 42 | [Phantom Squatting: AI-Hallucinated Domains as a Software Supply Chain Vector](<https://unit42.paloaltonetworks.com/phantom-squatting-hallucinated-web-domains/>) | 2 | 2 |
| 2026-06-30 | Sekoia | [Don't Eat the ChocoPoCs: Trojanised PoCs Hit Researchers](<https://www.sekoia.com/blog/dont-eat-the-chocopocs-how-vulnerability-researchers-were-repeatedly-targeted-by-trojanised-exploits>) | 0 | 13 |
| 2026-06-30 | Securelist | [ToddyCat: your hidden email assistant. Part 2](<https://securelist.com/toddycat-apt-umbrij-tool-and-oauth/120251/>) | 9 | 1 |
| 2026-06-30 | Cyble | [Glitch SPY: An Emerging Android RAT Distributed Through a Fake Polish Rental App](<https://cyble.com/blog/glitch-spy-rat-distributed-via-fake-polish-app/>) | 2 | 3 |
| 2026-06-29 | The DFIR Report | [From Bing Search to Ransomware: Bumblebee and AdaptixC2 Deliver Akira](<https://thedfirreport.com/2026/06/29/from-bing-search-to-ransomware-bumblebee-and-adaptixc2-deliver-akira-3/>) | 9 | 29 |
| 2026-06-29 | Securelist | [The Gentlemen are knocking: сustom backdoors and evolving tactics](<https://securelist.com/the-gentlemen-raas/120447/>) | 0 | 1 |
| 2026-06-29 | Huntress | [Defence Impairment Olympics](<https://www.huntress.com/blog/mimikatz-credential-dumping-defence-impairment>) | 6 | 0 |
| 2026-06-26 | Securelist | [Beware of the license manager: how a Schneider Electric software vulnerability puts industrial facilities at risk](<https://securelist.com/tr/schneider-electric-cve-2024-2658-vulnerability/120436/>) | 2 | 0 |
| 2026-06-26 | Fortinet Threat Research | [From CI/CD to Cloud Data: How Shai Hulud Persistence Leads to Redshift Breach](<https://feeds.fortinet.com/~/958459373/0/fortinet/blog/threat-research~From-CICD-to-Cloud-Data-How-Shai-Hulud-Persistence-Leads-to-Redshift-Breach>) | 0 | 1 |
| 2026-06-26 | Seqrite | [Operation DragonReturn: China-Nexus Cyber Espionage Campaign Targeting Govt. of India/MoF Tax Infrastructure via Multi-Stage DcRAT Deployment](<https://www.seqrite.com/blog/operation-dragonreturn-china-nexus-cyber-espionage-campaign-targeting-govt-of-india-mof-tax-infrastructure-via-multi-stage-dcrat-deployment/>) | 34 | 3 |
| 2026-06-25 | Unit 42 | [CL-STA-1062 Targets Southeast Asian Governments and Critical Infrastructure](<https://unit42.paloaltonetworks.com/cl-sta-1062-tinyrct-backdoor/>) | 1 | 11 |
| 2026-06-25 | Google Threat Intelligence / Mandiant | [STOCKSTAY Another Day: The Latest Addition to Turla’s Intelligence Gathering Apparatus](<https://cloud.google.com/blog/topics/threat-intelligence/stockstay-turla-intelligence-gathering/>) | 10 | 0 |
| 2026-06-25 | Infoblox Threat Intel | [From San Pedro to Salinas: How a Chinese Framework “DCloud Uni-App” Powers a Global Scam Economy](<https://www.infoblox.com/blog/threat-intelligence/from-san-pedro-to-salinas-how-a-chinese-framework-dcloud-uni-app-powers-a-global-scam-economy/>) | 0 | 7 |
| 2026-06-24 | Microsoft Threat Intelligence | [StealC and Amadey: Breaking down infostealers and the cybercrime services that deliver them](<https://www.microsoft.com/en-us/security/blog/2026/06/24/stealc-and-amadey-breaking-down-infostealers-and-the-cybercrime-services-that-deliver-them/>) | 15 | 24 |
| 2026-06-24 | Google Threat Intelligence / Mandiant | [Zero-Day Exploitation of Vulnerability (CVE-2026-20245) in Cisco Catalyst SD-WAN Manager](<https://cloud.google.com/blog/topics/threat-intelligence/zero-day-exploitation-cisco-catalyst-sd-wan-manager/>) | 0 | 8 |
| 2026-06-24 | Securelist | [StrikeShark: investigating a new campaign delivering Cobalt Strike through SharkLoader](<https://securelist.com/strikeshark-campaign/120326/>) | 8 | 4 |
| 2026-06-24 | Symantec Threat Intelligence | [Backdoor.Mistic: New Backdoor May be Linked to Ransomware Access Broker](<https://www.security.com/threat-intelligence/new-mistic-backdoor-modelorat>) | 9 | 2 |
| 2026-06-24 | Datadog Security Labs | [Behind the console: An AiTM phishing kit harvesting AWS console credentials and beyond](<https://securitylabs.datadoghq.com/articles/behind-the-console-aws-aitm-phishing-kit-and-beyond/>) | 0 | 7 |
| 2026-06-23 | Unit 42 | [OpenClaw’s Skill Marketplace and the Emerging AI Supply Chain Threat](<https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/>) | 5 | 10 |
| 2026-06-23 | SentinelLabs | [macOS.Gaslight \| Rust Backdoor Turns Prompt Injection on the Analyst, Not the Sandbox](<https://www.sentinelone.com/labs/macos-gaslight-rust-backdoor-turns-prompt-injection-on-the-analyst-not-the-sandbox/>) | 4 | 1 |
| 2026-06-23 | Zscaler ThreatLabz | [Payouts King Ransomware Initial Access Broker Deploys New Edgecution Malware](<https://www.zscaler.com/blogs/security-research/payouts-king-ransomware-initial-access-broker-deploys-new-edgecution>) | 2 | 0 |
| 2026-06-23 | Bitdefender Labs | [Fake shops target shoppers across Europe with fake Samsung deals, counterfeit goods and World Cup scams](<https://www.bitdefender.com/en-us/blog/labs/fake-shops-europe-samsung-world-cup-scams>) | 0 | 29 |
| 2026-06-23 | ANY.RUN | [EvilTokens: How “Ghost” Code Threatens US and European Businesses](<https://any.run/cybersecurity-blog/eviltokens-ghost-code-analysis/>) | 1 | 0 |
| 2026-06-23 | Trend Micro Research | [From Langflow to Monero: Inside CVE-2026-33017 Cryptominer](<https://www.trendmicro.com/en_us/research/26/f/from-langflow-to-monero-inside-cve-2026-33017-cryptominer.html>) | 1 | 3 |
| 2026-06-22 | Sekoia | [ErrTraffic: A Growing ClickFix Malware Distribution Framework](<https://www.sekoia.com/blog/unveiling-errtraffic-inside-a-growing-clickfix-malware-distribution-framework>) | 0 | 7 |
| 2026-06-22 | Securelist | [A VBScript campaign distributed through WhatsApp deploying RMM software](<https://securelist.com/whatsapp-vbs-rmm-campaign/120290/>) | 0 | 6 |
| 2026-06-22 | Datadog Security Labs | [Detecting the Klue supply chain attack in Salesforce instances](<https://securitylabs.datadoghq.com/articles/detecting-the-klue-supply-chain-attack-in-salesforce/>) | 0 | 4 |
| 2026-06-19 | Seqrite | [Threat Actors Weaponizing RAR Archives to Target Thailand’s Healthcare Sector](<https://www.seqrite.com/blog/threat-actors-weaponizing-rar-archives-to-target-thailands-healthcare-sector/>) | 7 | 1 |
| 2026-06-19 | Elastic Security Labs | [Lost in relocation: analysis of a new loader distributing CASTLESTEALER](<https://www.elastic.co/security-labs/threat-command/oxloader-malware-loader-infostealer>) | 6 | 3 |
| 2026-06-18 | Zscaler ThreatLabz | [SmartApeSG Launches Okendo Reviews Supply Chain Attack](<https://www.zscaler.com/blogs/security-research/smartapesg-launches-okendo-reviews-supply-chain-attack>) | 0 | 6 |
| 2026-06-18 | ESET WeLiveSecurity | [Killing me gently: Inside Gentlemen’s EDR killer framework](<https://www.welivesecurity.com/en/eset-research/killing-me-gently-inside-gentlemens-edr-killer-framework/>) | 2 | 0 |
| 2026-06-18 | Huntress | [Cybercrime Breaches Klue: Salesforce Data Impacted for Many Victims, including Huntress](<https://www.huntress.com/blog/klue-breach-investigation>) | 0 | 5 |
| 2026-06-18 | Microsoft Threat Intelligence | [From package to postinstall payload: Inside the Mastra npm supply chain compromise by Sapphire Sleet](<https://www.microsoft.com/en-us/security/blog/2026/06/17/postinstall-payload-inside-mastra-npm-supply-chain-compromise/>) | 6 | 8 |
| 2026-06-17 | Zscaler ThreatLabz | [ClickFix Campaign Generated Via AI Delivers SmartRAT](<https://www.zscaler.com/blogs/security-research/clickfix-campaign-generated-ai-delivers-smartrat>) | 4 | 7 |
| 2026-06-17 | Censys | [AdaptixC2: Fingerprinting an Open-Source C2 Framework at Scale](<https://censys.com/blog/adaptixc2-open-source-c2-framework/>) | 0 | 27 |
| 2026-06-17 | Check Point Research | [From Stars to Upvotes: Fake Reputation Fueling a Crypto Clipboard Hijacker](<https://research.checkpoint.com/2026/from-stars-to-upvotes-fake-reputation-fueling-a-crypto-clipboard-hijacker/>) | 14 | 0 |
| 2026-06-17 | Trend Micro Research | [Threat Actors Abuse claude.ai Shared Chat for ClickFix Malvertising Campaign](<https://www.trendmicro.com/en_us/research/26/f/claudeai-shared-chat-abused-in-malvertising.html>) | 0 | 4 |
| 2026-06-16 | Huntress | [Potemkin Loader & RMMProject The Anatomy of a ClickFix Attack](<https://www.huntress.com/blog/potemkin-loader-rmmproject-clickfix-attack>) | 4 | 8 |
| 2026-06-16 | Symantec Threat Intelligence | [Hidden in Teams: DragonForce Attackers Weaponize Microsoft Teams Relays to Stay Hidden](<https://www.security.com/threat-intelligence/dragonforce-msteams-backdoor>) | 20 | 13 |
| 2026-06-16 | Securelist | [Dozens of malicious wallpapers found on Steam Workshop: gamers’ accounts at risk](<https://securelist.com/dozens-of-malicious-wallpapers-found-on-steam-workshop/120186/>) | 13 | 24 |
| 2026-06-16 | ESET WeLiveSecurity | [FishMonger’s arsenal upgraded: SprySOCKS for Windows](<https://www.welivesecurity.com/en/eset-research/fishmongers-arsenal-upgraded-sprysocks-windows/>) | 0 | 2 |
| 2026-06-15 | Huntress | [The Devil, Eight Million Emails, and a Whole Lot of Milk \| Phishing Stager Exposed](<https://www.huntress.com/blog/terminal-server-phishing-stager-exposed>) | 0 | 3 |
| 2026-06-12 | Zscaler ThreatLabz | [Shai-Hulud Campaign Evolution: Miasma, Hades, and AI Scanner Evasion](<https://www.zscaler.com/blogs/security-research/shai-hulud-campaign-evolution-miasma-hades-and-ai-scanner-evasion>) | 0 | 1 |
| 2026-06-12 | Censys | [The Package That Never Shipped: Following a USPS Smishing Kit Through Censys DNS Data](<https://censys.com/blog/following-a-usps-smishing-kit-through-censys-dns-data/>) | 0 | 5 |
| 2026-06-12 | Huntress | [Akira, LimeWire, and the Sour Taste of Data Exfiltration](<https://www.huntress.com/blog/akira-ransomware-limewire-data-exfiltration>) | 1 | 0 |
| 2026-06-12 | Cyble | [Borrowed Trust – Systematic Exploitation of Abandoned Cloud DNS Delegations to serve Thai Gambling SEO Content](<https://cyble.com/blog/borrowed-trust-cloud-dns-takeover-thai-gambling-seo-poisoning/>) | 1 | 3 |
| 2026-06-11 | Sekoia | [FSB’s matryoshka #3/3: Gamaredon's Gammasteel Infostealer](<https://www.sekoia.com/blog/fsbs-matryoshka-3-3-gamaredons-gifts-that-keeps-unpacking-gammasteel>) | 0 | 10 |
| 2026-06-11 | Sekoia | [FSB’s matryoshka #2/3: Gamaredon's Gammaload Malware](<https://www.sekoia.com/blog/fsbs-matryoshka-2-3-gamaredons-gifts-that-keeps-unpacking-gammaload>) | 2 | 20 |
| 2026-06-11 | Sekoia | [FSB’s matryoshka #1/3: Inside Gamaredon Cyber Operations](<https://www.sekoia.com/blog/fsbs-matryoshka-1-3-gamaredons-gifts-that-keeps-unpacking-gammaphish-and-gammaworm>) | 2 | 4 |
| 2026-06-11 | Sekoia | [From APT28 to RePythonNET: automating .NET malware analysis](<https://www.sekoia.com/blog/apt28-to-repythonnet-automating-net-malware-analysis>) | 1 | 0 |
| 2026-06-11 | Sekoia | [EvilTokens Kit: Device Code Phishing-as-a-service - Part 1](<https://www.sekoia.com/blog/new-widespread-eviltokens-kit-device-code-phishing-as-a-service-part-1>) | 0 | 34 |
| 2026-06-11 | Sekoia | [Silver Fox: The only Tax Audit Where Fine Print Installs Malware](<https://www.sekoia.com/blog/silver-fox-the-only-tax-audit-where-the-fine-print-installs-malware>) | 1 | 55 |
| 2026-06-11 | Sekoia | [OysterLoader Unmasked: The Multi-Stage Evasion Loader](<https://www.sekoia.com/blog/oysterloader-unmasked-the-multi-stage-evasion-loader>) | 0 | 15 |
| 2026-06-11 | Sekoia | [Meet IClickFix: a widespread framework using the ClickFix tactic](<https://www.sekoia.com/blog/meet-iclickfix-a-widespread-wordpress-targeting-framework-using-the-clickfix-tactic>) | 2 | 17 |
| 2026-06-11 | Sekoia | [Advent of Config Extraction, Part 4: Extracting TinyShell Configs](<https://www.sekoia.com/blog/advent-of-configuration-extraction-part-4-turning-capa-into-a-configuration-extractor-for-tinyshell-variant>) | 1 | 0 |
| 2026-06-11 | Sekoia | [Advent of Configuration Extraction, Part 3: SNOWLIGHT Config](<https://www.sekoia.com/blog/advent-of-configuration-extraction-part-3-mapping-got-plt-and-disassembling-the-snowlight-loader>) | 1 | 0 |
| 2026-06-11 | Sekoia | [Advent of Configuration Extraction, Part 2: QuasarRAT Config](<https://www.sekoia.com/blog/advent-of-configuration-extraction-part-2-unwrapping-quasarrats-configuration>) | 1 | 0 |
| 2026-06-11 | Sekoia | [Advent of Configuration Extraction, Part 1: Kaiji Configuration](<https://www.sekoia.com/blog/advent-of-configuration-extraction-part-1-pipeline-overview-first-steps-with-kaiji-configuration-unboxing>) | 1 | 0 |
| 2026-06-11 | Sekoia | [French NGO reporters without borders targeted by Calisto](<https://www.sekoia.com/blog/ngo-reporters-without-borders-targeted-by-calisto-in-recent-campaign>) | 0 | 16 |
| 2026-06-11 | Sekoia | [Booking.com Phishing Campaign Targeting Hotels and Customers](<https://www.sekoia.com/blog/phishing-campaigns-i-paid-twice-targeting-booking-com-hotels-and-customers>) | 2 | 3 |
| 2026-06-11 | Sekoia | [TransparentTribe Targets Indian Military with DeskRAT Malware](<https://www.sekoia.com/blog/transparenttribe-targets-indian-military-organisations-with-deskrat>) | 2 | 6 |
| 2026-06-11 | Sekoia | [PolarEdge Backdoor on QNAP: CVE-2023-20118 Analysis](<https://www.sekoia.com/blog/polaredge-backdoor-qnap-cve-2023-20118-analysis>) | 1 | 0 |
| 2026-06-11 | Sekoia | [APT28 Operation Phantom Net Voxel: BeardShell & Covenant](<https://www.sekoia.com/blog/apt28-operation-phantom-net-voxel>) | 20 | 0 |
| 2026-06-11 | Sekoia | [Silent Smishing : The Hidden Abuse of Cellular Router APIs](<https://www.sekoia.com/blog/silent-smishing-the-hidden-abuse-of-cellular-router-apis>) | 2 | 229 |
| 2026-06-11 | Sekoia | [The Sharp Taste of Mimo'lette: Mimo Targets Craft CMS](<https://www.sekoia.com/blog/the-sharp-taste-of-mimolette-analyzing-mimos-latest-campaign-targeting-craft-cms>) | 5 | 6 |
| 2026-06-11 | Sekoia | [ViciousTrap: Turning Edge Devices into Honeypots at Scale](<https://www.sekoia.com/blog/vicioustrap-infiltrate-control-lure-turning-edge-devices-into-honeypots-en-masse>) | 2 | 14 |
| 2026-06-11 | Sekoia | [Detecting Multi-Stage Infection Chains Madness](<https://www.sekoia.com/blog/detecting-multi-stage-infection-chains-madness>) | 0 | 5 |
| 2026-06-11 | Sekoia | [Interlock Ransomware: Evolving Under the Radar with ClickFix](<https://www.sekoia.com/blog/interlock-ransomware-evolving-under-the-radar>) | 31 | 30 |
| 2026-06-11 | Sekoia | [Lazarus ClickFake Interview Campaign: ClickFix Malware](<https://www.sekoia.com/blog/clickfake-interview-campaign-by-lazarus>) | 8 | 28 |
| 2026-06-11 | Sekoia | [ClearFake's Variant: Web3 Exploitation for Malware Delivery](<https://www.sekoia.com/blog/clearfakes-new-widespread-variant-increased-web3-exploitation-for-malware-delivery>) | 0 | 92 |
| 2026-06-11 | Sekoia | [PolarEdge: Unveiling an uncovered ORB network](<https://www.sekoia.com/blog/polaredge-unveiling-an-uncovered-iot-botnet>) | 6 | 25 |
| 2026-06-11 | Sekoia | [Cyber Threat Actors Impacting the Financial Sector in 2024](<https://www.sekoia.com/blog/cyber-threats-impacting-the-financial-sector-in-2024-focus-on-the-main-actors>) | 0 | 2 |
| 2026-06-11 | Sekoia | [RATatouille: Cooking Up Chaos in the I2P Kitchen](<https://www.sekoia.com/blog/ratatouille-cooking-up-chaos-in-the-i2p-kitchen>) | 0 | 4 |
| 2026-06-11 | Sekoia | [Supply Chain Attack Against Chrome Browser Extensions](<https://www.sekoia.com/blog/targeted-supply-chain-attack-against-chrome-browser-extensions>) | 2 | 86 |
| 2026-06-11 | Sekoia | [Sneaky 2FA: exposing a new AiTM Phishing-as-a-Service](<https://www.sekoia.com/blog/sneaky-2fa-exposing-a-new-aitm-phishing-as-a-service>) | 1 | 96 |
| 2026-06-11 | Sekoia | [Double-Tap: APT28-Linked Espionage on Kazakhstan](<https://www.sekoia.com/blog/double-tap-campaign-russia-nexus-apt-possibly-related-to-apt28-conducts-cyber-espionage-on-central-asia-and-kazakhstan-diplomatic-relations>) | 6 | 7 |
| 2026-06-11 | Sekoia | [Helldown Ransomware: An Overview of this Emerging Threat](<https://www.sekoia.com/blog/helldown-ransomware-an-overview-of-this-emerging-threat>) | 13 | 0 |
| 2026-06-11 | Sekoia | [ClickFix tactic: Revenge of detection – Detect Fake CAPTCHA](<https://www.sekoia.com/blog/clickfix-tactic-revenge-of-detection>) | 0 | 1 |
| 2026-06-11 | Sekoia | [ClickFix tactic: The Phantom Meet Infostealer Campaign](<https://www.sekoia.com/blog/clickfix-tactic-the-phantom-meet>) | 4 | 19 |
| 2026-06-11 | Sekoia | [Bulbature, beneath the waves of GobRAT](<https://www.sekoia.com/blog/bulbature-beneath-the-waves-of-gobrat>) | 42 | 13 |
| 2026-06-11 | Sekoia | [Hadooken and K4Spreader: The 8220 Gang's Latest Arsenal](<https://www.sekoia.com/blog/hadooken-and-k4spreader-the-8220-gangs-latest-arsenal>) | 0 | 7 |
| 2026-06-11 | Sekoia | [SilentSelfie: Major Campaign Against Kurdish Websites](<https://www.sekoia.com/blog/silentselfie-uncovering-a-major-watering-hole-campaign-against-kurdish-websites>) | 3 | 32 |
| 2026-06-11 | Sekoia | [WebDAV-as-a-Service: The Infrastructure Behind Emmenhtal](<https://www.sekoia.com/blog/webdav-as-a-service-uncovering-the-infrastructure-behind-emmenhtal-loader-distribution>) | 0 | 16 |
| 2026-06-11 | Sekoia | [Hunting typosquatted domains during the 2024 Olympics](<https://www.sekoia.com/blog/securing-gold-hunting-typosquatted-domains-during-the-olympics>) | 0 | 10 |
| 2026-06-11 | Sekoia | [Quad7 Operators' Next Moves And Associated Botnets](<https://www.sekoia.com/blog/a-glimpse-into-the-quad7-operators-next-moves-and-associated-botnets>) | 21 | 5 |
| 2026-06-11 | Sekoia | [Emulating and Detecting Scattered Spider-like Attacks](<https://www.sekoia.com/blog/emulating-and-detecting-scattered-spider-like-attacks>) | 0 | 1 |
| 2026-06-11 | Sekoia | [Solving the 7777 Botnet enigma: A cybersecurity quest](<https://www.sekoia.com/blog/solving-the-7777-botnet-enigma-a-cybersecurity-quest>) | 5 | 4 |
| 2026-06-11 | Sekoia | [MuddyWater replaces Atera by custom MuddyRot implant](<https://www.sekoia.com/blog/muddywater-replaces-atera-by-custom-muddyrot-implant-in-a-recent-campaign>) | 4 | 2 |
| 2026-06-11 | Sekoia | [PikaBot: a Guide to its Deep Secrets and Operations](<https://www.sekoia.com/blog/pikabot-a-guide-to-its-deep-secrets-and-operations>) | 1 | 0 |
| 2026-06-11 | ESET WeLiveSecurity | [OceanLotus: From external espionage to domestic targeting](<https://www.welivesecurity.com/en/eset-research/oceanlotus-external-espionage-domestic-targeting/>) | 0 | 4 |
| 2026-06-10 | Cyble | [FIFA World Cup 2026 Scams Are Already Active: Fake Domains, Phishing Sites, and How to Stay Safe](<https://cyble.com/blog/fifa-world-cup-2026-scams/>) | 0 | 1 |
| 2026-06-09 | Zscaler ThreatLabz | [Technical Analysis of MLTBackdoor](<https://www.zscaler.com/blogs/security-research/technical-analysis-mltbackdoor>) | 7 | 5 |
| 2026-06-08 | Microsoft Threat Intelligence | [AI brands as bait: How threat actors are using the AI hype in social engineering](<https://www.microsoft.com/en-us/security/blog/2026/06/08/ai-brands-as-bait-how-threat-actors-are-using-the-ai-hype-in-social-engineering/>) | 8 | 9 |
| 2026-06-08 | Securelist | [From cause to cash: a cross-border look at hacktivist activity](<https://securelist.com/tr/hacktivists-broaden-attack-geography/120115/>) | 103 | 7 |
| 2026-06-08 | Trend Micro Research | [Old WinRAR Flaw Fuels Attacks on Ukraine: How Unmanaged Software Keeps the Door Open](<https://www.trendmicro.com/en_us/research/26/f/old-winrar-flaw-fuels-attacks-on-ukraine.html>) | 0 | 13 |
| 2026-06-04 | Volexity | [VerdantBamboo: Just Another BRICKSTORM in the Firewall](<https://www.volexity.com/blog/2026/06/04/verdantbamboo-just-another-brickstorm-in-the-firewall/>) | 0 | 1 |
| 2026-06-03 | Huntress | [Inside .NET Loader Analysis: From Malspam to In-Memory Loader](<https://www.huntress.com/blog/malspam-to-loader-delivery-chain-analysis>) | 5 | 13 |
| 2026-06-03 | Check Point Research | [Impersonation, Click Hijacking, and TDS: Inside a Malware Distribution Ecosystem](<https://research.checkpoint.com/2026/impersonation-click-hijacking-and-tds-inside-a-malware-distribution-ecosystem/>) | 12 | 50 |
| 2026-06-03 | Symantec Threat Intelligence | [Espionage Campaign Targeted Stock Exchange Executive for Five Months](<https://www.security.com/threat-intelligence/stock-exchange-espionage>) | 19 | 1 |
| 2026-06-03 | Securelist | [Argamal: Malware hidden in hentai games](<https://securelist.com/argamal-rat-distributed-with-hentai-games/119999/>) | 19 | 8 |
| 2026-06-02 | ANY.RUN | [From Fake Purchase Orders to Remote Access: Analyzing the JS.MonoGlyphRAT Threat to US Enterprises](<https://any.run/cybersecurity-blog/monoglyphrat-attacks-us-enterprise/>) | 1 | 4 |
| 2026-06-02 | Unit 42 | [Operation FlutterBridge: macOS Malvertising Campaign Spreads New FlutterShell Backdoor](<https://unit42.paloaltonetworks.com/flutterbridge-new-fluttershell-backdoor/>) | 9 | 8 |
| 2026-05-29 | Seqrite | [Operation Dragon Weave : Uncovering a China-Linked Campaign Targeting Czech Republic and Taiwan Using Azure Cloud C2](<https://www.seqrite.com/blog/operation-dragon-weave-uncovering-a-china-linked-campaign-targeting-czech-republic-and-taiwan-using-azure-cloud-c2/>) | 12 | 1 |
| 2026-05-29 | Seqrite | [Operation XENOFISCAL: SideCopy deploying persistent XenoRAT targeting the MoF, Afghanistan](<https://www.seqrite.com/blog/operation-xenofiscal-sidecopy-deploying-persistent-xenorat-targeting-the-mof-afghanistan/>) | 9 | 5 |
| 2026-05-28 | Microsoft Threat Intelligence | [The Gentlemen ransomware: Dissecting a self-propagating Go encryptor](<https://www.microsoft.com/en-us/security/blog/2026/05/28/the-gentlemen-ransomware-dissecting-a-self-propagating-go-encryptor/>) | 2 | 1 |
| 2026-05-28 | Securelist | [Pirates in the crosshairs: how one cybercrime gang has been infecting book, movie, and TV show fans for years](<https://securelist.com/video-books-pirates-miners-rat/119943/>) | 3 | 10 |
| 2026-05-27 | Cyble | [OverlayPhantom: The Android Banking Trojan Hiding in Plain Sight](<https://cyble.com/blog/overlayphantom-android-banking-trojan/>) | 3 | 2 |
| 2026-05-26 | Red Canary | [Intelligence Insights: May 2026](<https://redcanary.com/blog/threat-intelligence/intelligence-insights-may-2026/>) | 0 | 2 |
| 2026-05-26 | Trend Micro Research | [Smart Contracts for C&C: How ClearFake Hid in Plain Sight on BSC Testnet](<https://www.trendmicro.com/en_us/research/26/e/smart-contracts-for-command-and-control.html>) | 0 | 2 |
| 2026-05-22 | Check Point Research | [Fast and Furious – Nimbus Manticore Operations During the Iranian Conflict](<https://research.checkpoint.com/2026/fast-and-furious-nimbus-manticore-operations-during-the-iranian-conflict/>) | 27 | 24 |
| 2026-05-22 | Unit 42 | [Tracking Iranian APT Screening Serpens’ 2026 Espionage Campaigns](<https://unit42.paloaltonetworks.com/tracking-iran-apt-screening-serpens/>) | 12 | 24 |
| 2026-05-22 | Securelist | [Cloud Atlas activity in the second half of 2025 and early 2026: new tools and a new payload](<https://securelist.com/cloud-atlas-2026/119895/>) | 67 | 37 |
| 2026-05-22 | Elastic Security Labs | [PHANTOMPULSE: anatomy of a hijackable blockchain-C2 RAT](<https://www.elastic.co/security-labs/threat-command/blockchain-c2-phantompulse-rat-sinkhole>) | 3 | 9 |
| 2026-05-21 | Cyble | [JOMANGY: INJ3CTOR3’s Self-Healing FreePBX Toll Fraud Campaign](<https://cyble.com/blog/jomangy-inj3ctor3s-self-healing-freepbx-toll-fraud-campaign/>) | 2 | 13 |
| 2026-05-21 | Huntress | [The Gentleman Ransomware \| Defense Evasion TTPs Uncovered \| Huntress](<https://www.huntress.com/blog/the-gentlemen-ransomware-defense-evasion-ttps>) | 1 | 1 |
| 2026-05-20 | Seqrite | [Operation Dragon Whistle: UNG0002 Targets Chinese Academia via Weaponized Institutional Lure](<https://www.seqrite.com/blog/operation-dragon-whistle-ung002-targets-chinese-academia-via-weaponized-institutional-lure/>) | 7 | 2 |
| 2026-05-20 | Unit 42 | [Tracking TamperedChef Clusters via Certificate and Code Reuse](<https://unit42.paloaltonetworks.com/tracking-tampered-chef-clusters/>) | 2 | 4 |
| 2026-05-19 | Microsoft Threat Intelligence | [Exposing Fox Tempest: A malware-signing service operation](<https://www.microsoft.com/en-us/security/blog/2026/05/19/exposing-fox-tempest-a-malware-signing-service-operation/>) | 3 | 2 |
| 2026-05-19 | Bitdefender Labs | [Microsoft’s MSHTA Legacy Tool Still Powers Malware Campaigns on Windows](<https://www.bitdefender.com/en-us/blog/labs/microsofts-mshta-legacy-malware-windows>) | 4 | 6 |
| 2026-05-19 | Trend Micro Research | [Inside SHADOW-WATER-063’s Banana RAT: From Build Server to Banking Fraud](<https://www.trendmicro.com/en_us/research/26/e/banana-rat.html>) | 4 | 4 |
| 2026-05-15 | Unit 42 | [Gremlin Stealer's Evolved Tactics: Hiding in Plain Sight With Resource Files](<https://unit42.paloaltonetworks.com/gremlin-stealer-evolution/>) | 11 | 1 |
| 2026-05-14 | Microsoft Threat Intelligence | [Kazuar: Anatomy of a nation-state botnet](<https://www.microsoft.com/en-us/security/blog/2026/05/14/kazuar-anatomy-of-a-nation-state-botnet/>) | 4 | 1 |
| 2026-05-14 | Securelist | [Kimsuky targets organizations with PebbleDash-based tools](<https://securelist.com/kimsuky-appleseed-pebbledash-campaigns/119785/>) | 7 | 23 |
| 2026-05-14 | Infoblox Threat Intel | [Lookalike Domains Expose the iPhone Theft Economy](<https://www.infoblox.com/blog/threat-intelligence/lookalike-domains-expose-the-iphone-theft-economy/>) | 0 | 3 |
| 2026-05-14 | ESET WeLiveSecurity | [FrostyNeighbor: Fresh mischief and digital shenanigans](<https://www.welivesecurity.com/en/eset-research/frostyneighbor-fresh-mischief-digital-shenanigans/>) | 0 | 4 |
| 2026-05-14 | Darktrace | [Chinese APT Campaign Targets Entities with Updated FDMTP Backdoor](<https://www.darktrace.com/blog/chinese-apt-campaign-targets-entities-with-updated-fdmtp-backdoor>) | 9 | 4 |
| 2026-05-14 | Datadog Security Labs | [Backdoored Cemu release linked to TanStack and Mistral supply chain campaign](<https://securitylabs.datadoghq.com/articles/backdoored-cemu-release-teampcp-supply-chain-campaign/>) | 4 | 1 |
| 2026-05-14 | Datadog Security Labs | [Backdoored node-ipc npm releases steal developer credentials through DNS queries](<https://securitylabs.datadoghq.com/articles/node-ipc-npm-malware-analysis/>) | 4 | 0 |
| 2026-05-13 | Check Point Research | [Thus Spoke…The Gentlemen](<https://research.checkpoint.com/2026/thus-spoke-the-gentlemen/>) | 33 | 0 |
| 2026-05-13 | Trend Micro Research | [Analyzing TeamPCP’s Supply Chain Attacks: Checkmarx KICS and elementary-data in CI/CD Credential Theft](<https://www.trendmicro.com/en_us/research/26/e/analyzing-teampcp-supply-chain-attacks.html>) | 0 | 1 |
| 2026-05-13 | Datadog Security Labs | [Shai-Hulud Goes Open Source](<https://securitylabs.datadoghq.com/articles/shai-hulud-open-source-framework-static-analysis/>) | 0 | 2 |
| 2026-05-12 | Censys | [The Ultimate Guide to Detection Engineering with Censys](<https://censys.com/blog/ultimate-guide-to-detection-engineering-with-censys/>) | 0 | 1 |
| 2026-05-11 | The DFIR Report | [Flash Alert: EtherRat and TukTuk C2 End in The Gentleman Ransomware](<https://thedfirreport.com/2026/05/11/flash-alert-etherrat-and-tuktuk-c2-end-in-the-gentleman-ransomware/>) | 18 | 1 |
| 2026-05-07 | Huntress | [Threat Actors Weaponize Tiflux RMMs in Malspam Attacks](<https://www.huntress.com/blog/tiflux-rmm-install>) | 3 | 8 |
| 2026-05-07 | Seqrite | [Operation GriefLure: Dissecting an APT Campaign Targeting Vietnam’s Military Telecom & Philippine Healthcare](<https://www.seqrite.com/blog/operation-grieflure-dissecting-an-apt-campaign-targeting-vietnams-military-telecom-philippine-healthcare/>) | 0 | 2 |
| 2026-05-07 | Cyble | [Operation HumanitarianBait: An Infostealer Campaign in Disguise](<https://cyble.com/blog/operation-humanitarianbait-infostealer-campaign/>) | 3 | 4 |
| 2026-05-07 | Unit 42 | [Threat Brief: Exploitation of PAN-OS Captive Portal Zero-Day for Unauthenticated Remote Code Execution](<https://unit42.paloaltonetworks.com/captive-portal-zero-day/>) | 1 | 6 |
| 2026-05-07 | Elastic Security Labs | [TCLBANKER: Brazilian Banking Trojan Spreading via WhatsApp and Outlook](<https://www.elastic.co/security-labs/threat-command/tclbanker-brazilian-banking-trojan>) | 4 | 14 |
| 2026-05-06 | Securelist | [OceanLotus suspected of using PyPI to deliver ZiChatBot malware](<https://securelist.com/oceanlotus-suspected-pypi-zichatbot-campaign/119603/>) | 17 | 0 |
| 2026-05-06 | Seqrite | [Operation Silent Rotor: Targeted Campaign Compromises Unmanned Aviation Sector Ahead of Moscow Summit](<https://www.seqrite.com/blog/operation-silent-rotor-rust-malware-unmanned-aviation-sector/>) | 6 | 5 |
| 2026-05-05 | Zscaler ThreatLabz | [Malicious OpenClaw Skill Distributes Remcos RAT and GhostLoader](<https://www.zscaler.com/blogs/security-research/malicious-openclaw-skill-distributes-remcos-rat-and-ghostloader>) | 4 | 18 |
| 2026-05-05 | Securelist | [DAEMON Tools software infected — supply chain attack ongoing since April 8, 2026](<https://securelist.com/tr/daemon-tools-backdoor/119654/>) | 24 | 4 |
| 2026-05-05 | ESET WeLiveSecurity | [A rigged game: ScarCruft compromises gaming platform in a supply-chain attack](<https://www.welivesecurity.com/en/eset-research/rigged-game-scarcruft-compromises-gaming-platform-supply-chain-attack/>) | 1 | 5 |
| 2026-05-05 | Trend Micro Research | [InstallFix and Claude Code: How Fake Install Pages Lead to Real Compromise](<https://www.trendmicro.com/en_us/research/26/e/installfix-and-claude-code.html>) | 2 | 3 |
| 2026-05-04 | Microsoft Threat Intelligence | [Breaking the code: Multi-stage ‘code of conduct’ phishing campaign leads to AiTM token compromise](<https://www.microsoft.com/en-us/security/blog/2026/05/04/breaking-the-code-multi-stage-code-of-conduct-phishing-campaign-leads-to-aitm-token-compromise/>) | 3 | 5 |
| 2026-05-04 | Huntress | [dMSA Ouroboros: Self-Sustaining Credential Extraction in Windows Server 2025](<https://www.huntress.com/blog/dmsa-ouroboros-credential-extraction-windows-server-2025>) | 1 | 0 |
| 2026-05-01 | Censys | [The cPanel Situation Is…](<https://censys.com/blog/the-cpanel-situation-is/>) | 0 | 1 |
| 2026-04-30 | Unit 42 | [That AI Extension Helping You Write Emails? It’s Reading Them First](<https://unit42.paloaltonetworks.com/high-risk-gen-ai-browser-extensions/>) | 5 | 12 |
| 2026-04-30 | Microsoft Threat Intelligence | [Email threat landscape: Q1 2026 trends and insights](<https://www.microsoft.com/en-us/security/blog/2026/04/30/email-threat-landscape-q1-2026-trends-and-insights/>) | 0 | 3 |
| 2026-04-30 | Huntress | [ClickFix Removes Your Background but Leaves the Malware](<https://www.huntress.com/blog/clickfix-castleloader-backgroundfix>) | 2 | 20 |
| 2026-04-30 | Trend Micro Research | [Inside Shadow-Earth-053: A China-Aligned Cyberespionage Campaign Against Government and Defense Sectors in Asia](<https://www.trendmicro.com/en_us/research/26/d/inside-shadow-earth-053.html>) | 0 | 3 |
| 2026-04-30 | Huntress | [Komari Red: The Monitoring Tool with a Built-in Reverse Shell](<https://www.huntress.com/blog/komari-c2-agent-abuse>) | 0 | 3 |
| 2026-04-29 | Bitdefender Labs | [Operation Road Trap: Fake toll and parking texts are spreading worldwide](<https://www.bitdefender.com/en-us/blog/labs/operation-road-trap>) | 10 | 0 |
| 2026-04-28 | Check Point Research | [VECT: Ransomware by design, Wiper by accident](<https://research.checkpoint.com/2026/vect-ransomware-by-design-wiper-by-accident/>) | 6 | 0 |
| 2026-04-24 | Cyble | [Operation TrustTrap: Anatomy of a Large-Scale Deceptive Domain Spoofing Campaign](<https://cyble.com/blog/operation-trusttrap-domain-spoofing-campaign/>) | 0 | 1 |
| 2026-04-23 | Infoblox Threat Intel | [Hold the Phone! International Revenue Share Fraud Driven by Fake CAPTCHAs](<https://www.infoblox.com/blog/threat-intelligence/hold-the-phone-international-revenue-share-fraud-driven-by-fake-captchas/>) | 0 | 6 |
| 2026-04-22 | Censys | [Oluomo: Microsoft OAuth AiTM Phishing Using a Naturalization-Form Lure](<https://censys.com/blog/oluomo-microsoft-oauth-aitm-phishing-using-a-naturalization-form-lure/>) | 1 | 27 |
| 2026-04-22 | Zscaler ThreatLabz | [Tropic Trooper Pivots to AdaptixC2 and Custom Beacon Listener](<https://www.zscaler.com/blogs/security-research/tropic-trooper-pivots-adaptixc2-and-custom-beacon-listener>) | 0 | 2 |
| 2026-04-22 | The DFIR Report | [Bissa Scanner Exposed: AI-Assisted Mass Exploitation and Credential Harvesting](<https://thedfirreport.com/2026/04/22/bissa-scanner-exposed-ai-assisted-mass-exploitation-and-credential-harvesting/>) | 0 | 2 |
| 2026-04-22 | Huntress | [Untangling a Linux Incident With an OpenAI Twist (Part 2)](<https://www.huntress.com/blog/codex-part-two>) | 1 | 8 |
| 2026-04-20 | Huntress | [Nightmare-Eclipse Tooling Seen in Real-World Intrusion](<https://www.huntress.com/blog/nightmare-eclipse-intrusion>) | 1 | 3 |
| 2026-04-20 | Check Point Research | [DFIR Report – The Gentlemen & SystemBC: A Sneak Peek Behind the Proxy](<https://research.checkpoint.com/2026/dfir-report-the-gentlemen/>) | 25 | 5 |
| 2026-04-17 | Unit 42 | [Threat Brief: Escalation of Cyber Risk Related to Iran (Updated April 17)](<https://unit42.paloaltonetworks.com/iranian-cyberattacks-2026/>) | 0 | 106 |
| 2026-04-17 | Huntress | [Uptick in Bomgar RMM Exploitation](<https://www.huntress.com/blog/uptick-bomgar-exploitation>) | 4 | 1 |
| 2026-04-17 | Huntress | [Untangling a Linux Incident With an OpenAI Twist](<https://www.huntress.com/blog/codex-part-one>) | 0 | 1 |
| 2026-04-16 | Unit 42 | [A Deep Dive Into Attempted Exploitation of CVE-2023-33538](<https://unit42.paloaltonetworks.com/exploitation-of-cve-2023-33538/>) | 9 | 18 |
| 2026-04-16 | Zscaler ThreatLabz | [Payouts King Takes Aim at the Ransomware Throne](<https://www.zscaler.com/blogs/security-research/payouts-king-takes-aim-ransomware-throne>) | 2 | 0 |
| 2026-04-16 | Microsoft Threat Intelligence | [Dissecting Sapphire Sleet’s macOS intrusion from lure to compromise](<https://www.microsoft.com/en-us/security/blog/2026/04/16/dissecting-sapphire-sleets-macos-intrusion-from-lure-to-compromise/>) | 12 | 10 |
| 2026-04-15 | Cyble | [MiningDropper – A Global Modular Android Malware Campaign Operating at Scale](<https://cyble.com/blog/miningdropper-global-modular-android-malware/>) | 0 | 28 |
| 2026-04-14 | Huntress | [When PUPs Grow Fangs: Dragon Boss Solutions' $10 Supply Chain Risk](<https://www.huntress.com/blog/pups-grow-fangs>) | 3 | 9 |
| 2026-04-14 | Elastic Security Labs | [Phantom in the vault: Obsidian abused to deliver PhantomPulse RAT](<https://www.elastic.co/security-labs/threat-command/phantom-in-the-vault>) | 3 | 11 |
| 2026-04-10 | Infoblox Threat Intel | [Scams, Slaves and (Malware-as-a) Service: Tracking a Trojan to Cambodia’s Scam Centers](<https://www.infoblox.com/blog/threat-intelligence/scams-slaves-and-malware-as-a-service-tracking-a-trojan-to-cambodias-scam-centers/>) | 3 | 14 |
| 2026-04-09 | Zscaler ThreatLabz | [In-Memory Loader Drops ScreenConnect](<https://www.zscaler.com/blogs/security-research/memory-loader-drops-screenconnect>) | 8 | 3 |
| 2026-04-08 | Censys | [Iranian-Affiliated APT Targeting of Rockwell/Allen-Bradley PLCs](<https://censys.com/blog/iranian-affiliated-apt-targeting-rockwell-allen-bradley-plcs/>) | 0 | 1 |
| 2026-04-07 | Unit 42 | [Cracks in the Bedrock: Escaping the AWS AgentCore Sandbox](<https://unit42.paloaltonetworks.com/bypass-of-aws-sandbox-network-isolation-mode/>) | 0 | 1 |
| 2026-04-07 | Huntress | [Decoding NightSpire: Ransomware IOCs Aren't Set in Stone](<https://www.huntress.com/blog/nightspire-ransomware>) | 2 | 0 |
| 2026-04-06 | Unit 42 | [Understanding Current Threats to Kubernetes Environments](<https://unit42.paloaltonetworks.com/modern-kubernetes-threats/>) | 3 | 3 |
| 2026-04-06 | Microsoft Threat Intelligence | [Storm-1175 focuses gaze on vulnerable web-facing assets in high-tempo Medusa ransomware operations](<https://www.microsoft.com/en-us/security/blog/2026/04/06/storm-1175-focuses-gaze-on-vulnerable-web-facing-assets-in-high-tempo-medusa-ransomware-operations/>) | 1 | 6 |
| 2026-04-06 | Censys | [Hackers Are Attempting to Turn ComfyUI Servers Into a Cryptomining Proxy Botnet](<https://censys.com/blog/comfyui-servers-cryptomining-proxy-botnet/>) | 3 | 3 |
| 2026-04-06 | Seqrite | [Advisory: Middle East Conflict & Cyber Escalation](<https://www.seqrite.com/blog/iran-us-israel-cyberwar-2026-analysis/>) | 0 | 4 |
| 2026-04-03 | Zscaler ThreatLabz | [Supply Chain Attacks Surge in March 2026](<https://www.zscaler.com/blogs/security-research/supply-chain-attacks-surge-march-2026>) | 0 | 3 |
| 2026-04-03 | NVISO Labs | [The Axios npm supply chain incident: fake dependency, real backdoor](<https://blog.nviso.eu/2026/04/03/the-axios-npm-supply-chain-incident-fake-dependency-real-backdoor/>) | 10 | 5 |
| 2026-04-02 | Censys | [Cutting Through the Noise: A Technique-Based Approach to Hunting Web-Delivered Malware](<https://censys.com/blog/technique-based-approach-hunting-web-delivered-malware/>) | 7 | 10 |
| 2026-04-01 | Microsoft Threat Intelligence | [Mitigating the Axios npm supply chain compromise](<https://www.microsoft.com/en-us/security/blog/2026/04/01/mitigating-the-axios-npm-supply-chain-compromise/>) | 5 | 3 |
| 2026-04-01 | Zscaler ThreatLabz | [Anthropic Claude Code Leak](<https://www.zscaler.com/blogs/security-research/anthropic-claude-code-leak>) | 6 | 10 |
| 2026-04-01 | Unit 42 | [Threat Brief: Widespread Impact of the Axios Supply Chain Attack](<https://unit42.paloaltonetworks.com/axios-supply-chain-attack/>) | 9 | 5 |
| 2026-04-01 | Elastic Security Labs | [Elastic releases detections for the Axios supply chain compromise](<https://www.elastic.co/security-labs/blog/axios-supply-chain-compromise-detections>) | 4 | 4 |
| 2026-04-01 | Elastic Security Labs | [Inside the Axios supply chain compromise - one RAT to rule them all](<https://www.elastic.co/security-labs/threat-command/axios-one-rat-to-rule-them-all>) | 3 | 3 |
| 2026-03-31 | Huntress | [Supply Chain Compromise of axios npm Package](<https://www.huntress.com/blog/supply-chain-compromise-axios-npm-package>) | 4 | 5 |
| 2026-03-31 | Unit 42 | [Weaponizing the Protectors: TeamPCP’s Multi-Stage Supply Chain Attack on Security Infrastructure](<https://unit42.paloaltonetworks.com/teampcp-supply-chain-attacks/>) | 0 | 2 |
| 2026-03-31 | Zscaler ThreatLabz | [Latest Xloader Obfuscation Methods and Network Protocol](<https://www.zscaler.com/blogs/security-research/latest-xloader-obfuscation-methods-and-network-protocol>) | 3 | 0 |
| 2026-03-31 | Infoblox Threat Intel | [Patterns, Pirates, and Provider Action: What We Learned Working with Keitaro](<https://www.infoblox.com/blog/threat-intelligence/patterns-pirates-and-provider-action-what-we-learned-working-with-keitaro/>) | 0 | 1 |
| 2026-03-31 | Check Point Research | [Operation TrueChaos: 0-Day Exploitation Against Southeast Asian Government Targets](<https://research.checkpoint.com/2026/operation-truechaos-0-day-exploitation-against-southeast-asian-government-targets/>) | 3 | 3 |
| 2026-03-31 | Unit 42 | [Double Agents: Exposing Security Blind Spots in GCP Vertex AI](<https://unit42.paloaltonetworks.com/double-agents-vertex-ai/>) | 0 | 1 |
| 2026-03-31 | Seqrite | [Operation DualScript – A Multi-Stage PowerShell Malware Campaign Targeting Cryptocurrency and Financial Activity](<https://www.seqrite.com/blog/operation-dualscript-powershell-malware-retrorat-analysis/>) | 0 | 2 |
| 2026-03-31 | Elastic Security Labs | [Fake Installers to Monero: A Multi-Tool Mining Operation](<https://www.elastic.co/security-labs/threat-command/fake-installers-to-monero>) | 10 | 27 |
| 2026-03-30 | Cyble | [Professional Networks Under Attack: Vietnam-Linked Actors Deploy PXA Stealer in Global Infostealer Campaign](<https://cyble.com/blog/professional-networks-under-attack-by-infostealer/>) | 0 | 5 |
| 2026-03-27 | Censys | [Under CTRL: Dissecting a Previously Undocumented Russian .Net Access Framework](<https://censys.com/blog/under-ctrl-dissecting-a-previously-undocumented-russian-net-access-framework/>) | 0 | 4 |
| 2026-03-27 | ESET WeLiveSecurity | [A cunning predator: How Silver Fox preys on Japanese firms this tax season](<https://www.welivesecurity.com/en/business-security/cunning-predator-how-silver-fox-preys-japanese-firms-tax-season/>) | 0 | 1 |
| 2026-03-27 | Elastic Security Labs | [Elastic Security Labs uncovers BRUSHWORM and BRUSHLOGGER](<https://www.elastic.co/security-labs/threat-command/brushworm-targets-financial-services>) | 2 | 1 |
| 2026-03-26 | Unit 42 | [Converging Interests: Analysis of Threat Clusters Targeting a Southeast Asian Government](<https://unit42.paloaltonetworks.com/espionage-campaigns-target-se-asian-government-org/>) | 10 | 3 |
| 2026-03-26 | Infoblox Threat Intel | [No Reach, No Risk: The Keitaro Abuse in Modern Cybercrime Distribution](<https://www.infoblox.com/blog/threat-intelligence/no-reach-no-risk-the-keitaro-abuse-in-modern-cybercrime-distribution/>) | 1 | 36 |
| 2026-03-26 | Elastic Security Labs | [Illuminating VoidLink: Technical analysis of the VoidLink rootkit framework](<https://www.elastic.co/security-labs/threat-command/illuminating-voidlink>) | 0 | 2 |
| 2026-03-23 | Huntress | [Threat Actors Abuse Railway.com PaaS as Microsoft 365 Token Attack Infrastructure](<https://www.huntress.com/blog/railway-paas-m365-token-replay-campaign>) | 0 | 13 |
| 2026-03-20 | Elastic Security Labs | [Linux & Cloud Detection Engineering - TeamPCP Container Attack Scenario](<https://www.elastic.co/security-labs/blog/teampcp-container-attack-scenario>) | 0 | 4 |
| 2026-03-19 | Red Canary | [Intelligence Insights: March 2026](<https://redcanary.com/blog/threat-intelligence/intelligence-insights-march-2026/>) | 0 | 3 |
| 2026-03-19 | Microsoft Threat Intelligence | [When tax season becomes cyberattack season: Phishing and malware campaigns using tax-related lures](<https://www.microsoft.com/en-us/security/blog/2026/03/19/when-tax-season-becomes-cyberattack-season-phishing-and-malware-campaigns-using-tax-related-lures/>) | 1 | 6 |
| 2026-03-19 | Huntress | [How a Tax Search Leads to Kernel-Mode AV/EDR Kill](<https://www.huntress.com/blog/w2-malvertising-to-kernel-mode-edr-kill>) | 7 | 13 |
| 2026-03-19 | Unit 42 | [Analyzing the Current State of AI Use in Malware](<https://unit42.paloaltonetworks.com/ai-use-in-malware/>) | 4 | 0 |
| 2026-03-19 | Elastic Security Labs | [From Invitation to Infection: How SILENTCONNECT Delivers ScreenConnect](<https://www.elastic.co/security-labs/threat-command/silentconnect-delivers-screenconnect>) | 5 | 5 |
| 2026-03-18 | Bitdefender Labs | [Windsurf IDE Extension Drops Malware via Solana Blockchain](<https://www.bitdefender.com/en-us/blog/labs/windsurf-extension-malware-solana>) | 0 | 1 |
| 2026-03-17 | Seqrite | [Operation GhostMail: Russian APT exploits Zimbra Webmail to Target Ukraine State Agency](<https://www.seqrite.com/blog/operation-ghostmail-zimbra-xss-russian-apt-ukraine/>) | 1 | 2 |
| 2026-03-17 | Darktrace | [Darktrace Identifies Encryption in a World Leaks Ransomware Attack](<https://www.darktrace.com/blog/when-reality-diverges-from-the-playbook-darktrace-identifies-encryption-in-a-world-leaks-ransomware-attack>) | 0 | 4 |
| 2026-03-16 | Unit 42 | [Boggy Serpens Threat Assessment](<https://unit42.paloaltonetworks.com/boggy-serpens-threat-assessment/>) | 15 | 4 |
| 2026-03-13 | Seqrite | [Operation CamelClone: Multi-Region Espionage Campaign Targets Government and Defense Entities Amidst Regional Tensions](<https://www.seqrite.com/blog/operation-camelclone-multi-region-espionage-campaign-targets-government-and-defense-entities-amidst-regional-tensions/>) | 13 | 2 |
| 2026-03-13 | Lab52 | [DRILLAPP: new backdoor targeting Ukrainian entities with possible links to Laundry Bear](<https://lab52.io/blog/drillapp-new-backdoor-targeting-ukrainian-entities-with-possible-links-to-laundry-bear/>) | 0 | 15 |
| 2026-03-12 | Unit 42 | [Suspected China-Based Espionage Operation Against Military Targets in Southeast Asia](<https://unit42.paloaltonetworks.com/espionage-campaign-against-military-targets/>) | 7 | 8 |
| 2026-03-12 | Check Point Research | [“Handala Hack” – Unveiling Group’s Modus Operandi](<https://research.checkpoint.com/2026/handala-hack-unveiling-groups-modus-operandi/>) | 2 | 7 |
| 2026-03-12 | Microsoft Threat Intelligence | [Storm-2561 uses SEO poisoning to distribute fake VPN clients for credential theft](<https://www.microsoft.com/en-us/security/blog/2026/03/12/storm-2561-uses-seo-poisoning-to-distribute-fake-vpn-clients-for-credential-theft/>) | 11 | 18 |
| 2026-03-12 | Huntress | [Data Exfiltration and Threat Actor Infrastructure Exposed](<https://www.huntress.com/blog/data-exfiltration-threat-actor-infrastructure-exposed>) | 2 | 0 |
| 2026-03-12 | Red Canary | [Moving up the Assemblyline: Exposing malicious code in browser extensions](<https://redcanary.com/blog/threat-detection/assemblyline-browser-extensions/>) | 0 | 1 |
| 2026-03-11 | Huntress | [How Threat Actors Abuse Remote Management Tools \| Huntress](<https://www.huntress.com/blog/daisy-chaining-rogue-rmm-tools>) | 4 | 1 |
| 2026-03-11 | Bitdefender Labs | [Windows and macOS Malware Spreads via Fake “Claude Code” Google Ads](<https://www.bitdefender.com/en-us/blog/labs/fake-claude-code-google-ads-malware>) | 6 | 5 |
| 2026-03-10 | ESET WeLiveSecurity | [Sednit reloaded: Back in the trenches](<https://www.welivesecurity.com/en/eset-research/sednit-reloaded-back-trenches/>) | 2 | 0 |
| 2026-03-10 | Darktrace | [NetSupport RAT: Why Legitimate Tools Are as Damaging as Malware](<https://www.darktrace.com/blog/netsupport-rat-how-legitimate-tools-can-be-as-damaging-as-malware>) | 0 | 17 |
| 2026-03-06 | Huntress | [A Threat Actor Abuses Another Free Trial](<https://www.huntress.com/blog/threat-actor-abuses-elastic-cloud-siem>) | 0 | 2 |
| 2026-03-06 | Zscaler ThreatLabz | [Middle East Conflict Fuels Opportunistic Cyber Attacks](<https://www.zscaler.com/blogs/security-research/middle-east-conflict-fuels-opportunistic-cyber-attacks>) | 0 | 11 |
| 2026-03-06 | Huntress | [Unmasking an Attack Chain of MuddyWater](<https://www.huntress.com/blog/muddywater-attack-chain>) | 2 | 3 |
| 2026-03-06 | Unit 42 | [An Investigation Into Years of Undetected Operations Targeting High-Value Sectors](<https://unit42.paloaltonetworks.com/cl-unk-1068-targets-critical-sectors/>) | 24 | 11 |
| 2026-03-04 | Microsoft Threat Intelligence | [Inside Tycoon2FA: How a leading AiTM phishing kit operated at scale](<https://www.microsoft.com/en-us/security/blog/2026/03/04/inside-tycoon2fa-how-a-leading-aitm-phishing-kit-operated-at-scale/>) | 0 | 20 |
| 2026-03-04 | Huntress | [How Fake OpenClaw Installers Spread GhostSocks Malware](<https://www.huntress.com/blog/openclaw-github-ghostsocks-infostealer>) | 7 | 22 |
| 2026-03-03 | Check Point Research | [Silver Dragon Targets Organizations in Southeast Asia and Europe](<https://research.checkpoint.com/2026/silver-dragon-targets-organizations-in-southeast-asia-and-europe/>) | 31 | 14 |
| 2026-03-03 | Unit 42 | [Fooling AI Agents: Web-Based Indirect Prompt Injection Observed in the Wild](<https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/>) | 0 | 19 |
| 2026-03-02 | Zscaler ThreatLabz | [Dust Specter APT Targets Government Officials in Iraq](<https://www.zscaler.com/blogs/security-research/dust-specter-apt-targets-government-officials-iraq>) | 0 | 1 |
| 2026-03-02 | Huntress | [Fake Tech Support Delivers Havoc Command & Control](<https://www.huntress.com/blog/fake-tech-support-havoc-command-control>) | 6 | 7 |
| 2026-02-26 | Infoblox Threat Intel | [Abusing .arpa: The TLD That Isn’t Supposed to Host Anything](<https://www.infoblox.com/blog/threat-intelligence/abusing-arpa-the-tld-that-isnt-supposed-to-host-anything/>) | 0 | 2 |
| 2026-02-26 | Zscaler ThreatLabz | [APT37 Adds New Capabilities for Air-Gapped Networks](<https://www.zscaler.com/blogs/security-research/apt37-adds-new-capabilities-air-gapped-networks>) | 0 | 6 |
| 2026-02-26 | Lab52 | [PlugX Meeting Invitation via MSBuild and GDATA](<https://lab52.io/blog/plugx-meeting-invitation-via-msbuild-and-gdata/>) | 1 | 6 |
| 2026-02-23 | Check Point Research | [2025: The Untold Stories of Check Point Research](<https://research.checkpoint.com/2026/2025-the-untold-stories-of-check-point-research/>) | 2 | 3 |
| 2026-02-23 | The DFIR Report | [Apache ActiveMQ Exploit Leads to LockBit Ransomware](<https://thedfirreport.com/2026/02/23/apache-activemq-exploit-leads-to-lockbit-ransomware/>) | 3 | 4 |
| 2026-02-20 | Elastic Security Labs | [MIMICRAT: ClickFix Campaign Delivers Custom RAT via Compromised Legitimate Websites](<https://www.elastic.co/security-labs/threat-command/mimicrat-custom-rat-mimics-c2-frameworks>) | 4 | 4 |
| 2026-02-19 | ESET WeLiveSecurity | [PromptSpy ushers in the era of Android threats using GenAI](<https://www.welivesecurity.com/en/eset-research/promptspy-ushers-in-era-android-threats-using-genai/>) | 0 | 4 |
| 2026-02-18 | Elastic Security Labs | [Speeding APT Attack Confirmation with Attack Discovery, Workflows, and Agent Builder](<https://www.elastic.co/security-labs/blog/speeding-apt-attack-discovery-confirmation-with-attack-discovery-workflows-and-agent-builder>) | 0 | 1 |
| 2026-02-16 | Huntress | [A New RAT and a Hands-on-Keyboard Intrusion](<https://www.huntress.com/blog/clickfix-matanbuchus-astarionrat-analysis>) | 8 | 4 |
| 2026-02-13 | Lab52 | [Operation MacroMaze: new APT28 campaign using basic tooling and legit infrastructure](<https://lab52.io/blog/operation-macromaze-new-apt28-campaign-using-basic-tooling-and-legit-infrastructure/>) | 7 | 10 |
| 2026-02-13 | Darktrace | [CVE-2026-1731: How Darktrace Sees the BeyondTrust Exploitation Wave Unfolding](<https://www.darktrace.com/blog/cve-2026-1731-how-darktrace-sees-the-beyondtrust-exploitation-wave-unfolding>) | 3 | 8 |
| 2026-02-11 | Huntress | [Employee Monitoring and SimpleHelp Software Abused in \| Huntress](<https://www.huntress.com/blog/employee-monitoring-simplehelp-abused-in-ransomware-operations>) | 4 | 8 |
| 2026-02-11 | Bitdefender Labs | [LummaStealer Is Getting a Second Life Alongside CastleLoader](<https://www.bitdefender.com/en-us/blog/labs/lummastealer-second-life-castleloader>) | 0 | 3 |
| 2026-02-11 | Elastic Security Labs | [BADIIS to the Bone: New Insights to a Global SEO Poisoning Campaign](<https://www.elastic.co/security-labs/threat-command/badiis-to-the-bone-new-insights-to-global-seo-poisoning-campaign>) | 7 | 6 |
| 2026-02-10 | Elastic Security Labs | [SolarWinds Web Help Desk Exploitation - February 2026](<https://www.elastic.co/security-labs/blog/solarwinds-whd-exploitation>) | 0 | 5 |
| 2026-02-08 | Huntress | [Active Exploitation of SolarWinds Web Help Desk (CVE-2025-26399)](<https://www.huntress.com/blog/active-exploitation-solarwinds-web-help-desk-cve-2025-26399>) | 4 | 8 |
| 2026-02-06 | Elastic Security Labs | [DYNOWIPER: Destructive Malware Targeting Poland's Energy Sector](<https://www.elastic.co/security-labs/blog/dynowiper>) | 3 | 5 |
| 2026-02-05 | Bitdefender Labs | [Helpful Skills or Hidden Payloads? Bitdefender Labs Dives Deep into the OpenClaw Malicious Skill Trap](<https://www.bitdefender.com/en-us/blog/labs/helpful-skills-or-hidden-payloads-bitdefender-labs-dives-deep-into-the-openclaw-malicious-skill-trap>) | 0 | 2 |
| 2026-02-05 | Zscaler ThreatLabz | [Technical Analysis of Marco Stealer](<https://www.zscaler.com/blogs/security-research/technical-analysis-marco-stealer>) | 3 | 0 |
| 2026-02-05 | Darktrace | [AppleScript Abuse: Unpacking a macOS Phishing Campaign](<https://www.darktrace.com/blog/applescript-abuse-unpacking-a-macos-phishing-campaign>) | 3 | 5 |
| 2026-02-04 | Huntress | [They Got In Through SonicWall. Then They Tried to Kill \| Huntress](<https://www.huntress.com/blog/encase-byovd-edr-killer>) | 2 | 2 |
| 2026-02-04 | Check Point Research | [Amaranth-Dragon: Weaponizing CVE-2025-8088 for Targeted Espionage in the Southeast Asia](<https://research.checkpoint.com/2026/amaranth-dragon-weaponizes-cve-2025-8088-for-targeted-espionage/>) | 43 | 24 |
| 2026-02-03 | Infoblox Threat Intel | [Compromised Routers, DNS, and a TDS Hidden in Aeza Networks](<https://www.infoblox.com/blog/threat-intelligence/compromised-routers-dns-and-a-tds-hidden-in-aeza-networks/>) | 0 | 2 |
| 2026-01-30 | ESET WeLiveSecurity | [DynoWiper update: Technical analysis and attribution](<https://www.welivesecurity.com/en/eset-research/dynowiper-update-technical-analysis-attribution/>) | 7 | 1 |
| 2026-01-29 | Bitdefender Labs | [Android Trojan Campaign Uses Hugging Face Hosting for RAT Payload Delivery](<https://www.bitdefender.com/en-us/blog/labs/android-trojan-campaign-hugging-face-hosting-rat-payload>) | 6 | 10 |
| 2026-01-27 | Zscaler ThreatLabz | [APT Attacks Target Indian Government Using SHEETCREEP, FIREPOWER, and MAILCREEP \| Part 2](<https://www.zscaler.com/blogs/security-research/apt-attacks-target-indian-government-using-sheetcreep-firepower-and>) | 0 | 2 |
| 2026-01-26 | Zscaler ThreatLabz | [APT Attacks Target Indian Government Using GOGITTER, GITSHELLPAD, and GOSHELL \| Part 1](<https://www.zscaler.com/blogs/security-research/apt-attacks-target-indian-government-using-gogitter-gitshellpad-and-goshell>) | 0 | 2 |
| 2026-01-23 | ESET WeLiveSecurity | [ESET Research: Sandworm behind cyberattack on Poland’s power grid in late 2025](<https://www.welivesecurity.com/en/eset-research/eset-research-sandworm-cyberattack-poland-power-grid-late-2025/>) | 1 | 0 |
| 2026-01-22 | Huntress | [Huntress Catches SmarterMail Account Takeover Leading to RCE](<https://www.huntress.com/blog/smartermail-account-takeover-leading-to-rce>) | 0 | 28 |
| 2026-01-22 | Check Point Research | [KONNI Adopts AI to Generate PowerShell Backdoors](<https://research.checkpoint.com/2026/konni-targets-developers-with-ai-malware/>) | 14 | 0 |
| 2026-01-21 | Darktrace | [Darktrace Identifies Campaign Targeting South Korea Leveraging VS Code for Remote Access](<https://www.darktrace.com/blog/darktrace-identifies-campaign-targeting-south-korea-leveraging-vs-code-for-remote-access>) | 1 | 0 |
| 2026-01-20 | Seqrite | [Operation DupeHike : UNG0902 targets Russian employees with DUPERUNNER and AdaptixC2](<https://www.seqrite.com/blog/operation-dupehike-ung0902-targets-russian-employees-with-duperunner-and-adaptixc2/>) | 11 | 1 |
| 2026-01-19 | Seqrite | [Operation Nomad Leopard: Targeted Spear-Phishing Campaign Against Government Entities in Afghanistan](<https://www.seqrite.com/blog/operation-nomad-leopard-targeted-spear-phishing-campaign-against-government-entities-in-afghanistan/>) | 4 | 5 |
| 2026-01-16 | Huntress | [Dissecting CrashFix: KongTuke's New Toy](<https://www.huntress.com/blog/malicious-browser-extention-crashfix-kongtuke>) | 4 | 8 |
| 2026-01-14 | Microsoft Threat Intelligence | [Inside RedVDS: How a single virtual desktop provider fueled worldwide cybercriminal operations](<https://www.microsoft.com/en-us/security/blog/2026/01/14/inside-redvds-how-a-single-virtual-desktop-provider-fueled-worldwide-cybercriminal-operations/>) | 0 | 4 |
| 2026-01-14 | Check Point Research | [Sicarii Ransomware: Truth vs Myth](<https://research.checkpoint.com/2026/sicarii-ransomware-truth-vs-myth/>) | 41 | 0 |
| 2026-01-13 | Check Point Research | [Unveiling VoidLink – A Stealthy, Cloud-Native Linux Malware Framework](<https://research.checkpoint.com/2026/voidlink-the-cloud-native-malware-framework/>) | 9 | 0 |
| 2026-01-12 | Huntress | [Reflecting on AI in 2025: Faster Attacks, Same Old Tradecraft](<https://www.huntress.com/blog/ai-2025-faster-attacks-same-tradecraft>) | 6 | 0 |
| 2026-01-08 | Infoblox Threat Intel | [Scaling the Fraud Economy: Pig Butchering as a Service](<https://www.infoblox.com/blog/threat-intelligence/scaling-the-fraud-economy-pig-butchering-as-a-service/>) | 0 | 1 |
| 2026-01-08 | Darktrace | [Medusa Ransomware 2025: RMM Abuse in Ransomware Campaigns](<https://www.darktrace.com/blog/under-medusas-gaze-how-darktrace-uncovers-rmm-abuse-in-ransomware-campaigns>) | 0 | 16 |
| 2026-01-07 | Huntress | [ESXi Exploitation in the Wild](<https://www.huntress.com/blog/esxi-vm-escape-exploit>) | 5 | 0 |
| 2026-01-07 | Check Point Research | [Inside GoBruteforcer: AI-Generated Server Defaults, Weak Passwords, and Crypto-Focused Campaigns](<https://research.checkpoint.com/2026/inside-gobruteforcer-ai-generated-server-defaults-weak-passwords-and-crypto-focused-campaigns/>) | 9 | 5 |
| 2026-01-06 | Microsoft Threat Intelligence | [Phishing actors exploit complex routing and misconfigurations to spoof domains](<https://www.microsoft.com/en-us/security/blog/2026/01/06/phishing-actors-exploit-complex-routing-and-misconfigurations-to-spoof-domains/>) | 0 | 13 |
| 2026-01-01 | Objective-See | [The Mac Malware of 2025](<https://objective-see.org/blog/blog_0x84.html>) | 0 | 6 |
| 2025-12-31 | Huntress | [Rogue RMMs: Common Social Engineering Tactics We Saw in 2025](<https://www.huntress.com/blog/rogue-screenconnect-social-engineering-tactics-2025>) | 1 | 1 |
| 2025-12-22 | Seqrite | [UNG0801: Tracking Threat Clusters obsessed with AV Icon Spoofing targeting Israel](<https://www.seqrite.com/blog/ung0801-tracking-threat-clusters-obsessed-with-av-icon-spoofing-targeting-israel/>) | 6 | 0 |
| 2025-12-22 | Seqrite | [Indian Income Tax-Themed Phishing Campaign Targets Local Businesses](<https://www.seqrite.com/blog/indian-income-tax-themed-phishing-campaign-targets-local-businesses/>) | 2 | 0 |
| 2025-12-22 | Huntress | [Trial, Error & Typos: Malware Isn't Always 'Sophisticated' \| Huntress](<https://www.huntress.com/blog/trial-error-typos-malware-attacks-sophisticated>) | 3 | 0 |
| 2025-12-18 | Huntress | [Gladinet CentreStack/Triofox: Cryptography Vulnerability \| Huntress](<https://www.huntress.com/blog/active-exploitation-gladinet-centrestack-triofox-insecure-cryptography-vulnerability>) | 1 | 0 |
| 2025-12-18 | Huntress | [A Series of Unfortunate (RMM) Events](<https://www.huntress.com/blog/series-of-unfortunate-rmm-events>) | 0 | 1 |
| 2025-12-17 | The DFIR Report | [Cat’s Got Your Files: Lynx Ransomware](<https://thedfirreport.com/2025/12/17/cats-got-your-files-lynx-ransomware/>) | 6 | 3 |
| 2025-12-17 | Check Point Research | [GachiLoader: Defeating Node.js Malware with API Tracing](<https://research.checkpoint.com/2025/gachiloader-node-js-malware-with-api-tracing/>) | 304 | 0 |
| 2025-12-16 | Zscaler ThreatLabz | [BlindEagle Targets Colombian Government Agency with Caminho and DCRAT](<https://www.zscaler.com/blogs/security-research/blindeagle-targets-colombian-government-agency-caminho-and-dcrat>) | 1 | 0 |
| 2025-12-16 | Infoblox Threat Intel | [Parked Domains Become Weapons with Direct Search Advertising](<https://www.infoblox.com/blog/threat-intelligence/parked-domains-become-weapons-with-direct-search-advertising/>) | 1 | 0 |
| 2025-12-16 | Check Point Research | [Inside Ink Dragon: Revealing the Relay Network and Inner Workings of a Stealthy Offensive Operation](<https://research.checkpoint.com/2025/ink-dragons-relay-network-and-offensive-operation/>) | 17 | 0 |
| 2025-12-16 | NVISO Labs | [The Detection & Response Chronicles: Exploring Telegram Abuse](<https://blog.nviso.eu/2025/12/16/the-detection-response-chronicles-exploring-telegram-abuse/>) | 59 | 0 |
| 2025-12-15 | Microsoft Threat Intelligence | [Defending against the CVE-2025-55182 (React2Shell) vulnerability in React Server Components](<https://www.microsoft.com/en-us/security/blog/2025/12/15/defending-against-the-cve-2025-55182-react2shell-vulnerability-in-react-server-components/>) | 18 | 0 |
| 2025-12-12 | Seqrite | [Operation MoneyMount-ISO — Deploying Phantom Stealer via ISO-Mounted Executables](<https://www.seqrite.com/blog/operation-moneymount-iso-deploying-phantom-stealer-via-iso-mounted-executables/>) | 4 | 0 |
| 2025-12-11 | Elastic Security Labs | [NANOREMOTE, cousin of FINALDRAFT](<https://www.elastic.co/security-labs/threat-command/nanoremote>) | 6 | 0 |
| 2025-12-10 | Check Point Research | [Cracking ValleyRAT: From Builder Secrets to Kernel Rootkits](<https://research.checkpoint.com/2025/cracking-valleyrat-from-builder-secrets-to-kernel-rootkits/>) | 39 | 0 |
| 2025-12-10 | Huntress | [PeerBlight Linux Backdoor Exploits React2Shell CVE-2025-55182](<https://www.huntress.com/blog/peerblight-linux-backdoor-exploits-react2shell>) | 5 | 0 |
| 2025-12-09 | Huntress | [AI-Poisoning & AMOS Stealer: The Biggest Mac Threat \| Huntress](<https://www.huntress.com/blog/amos-stealer-chatgpt-grok-ai-trust>) | 2 | 0 |
| 2025-12-03 | Huntress | [Velociraptor Misuse, Pt. II: The Eye of the Storm](<https://www.huntress.com/blog/velociraptor-misuse-part-two-eye-of-the-storm>) | 2 | 0 |

## Named by several publishers but not blocked

Corroboration does not override a safety check. Each one says why.

- `github[.]com` (19 publishers, enrichment): sources disagree: at least one describes it as a victim or legitimate service
- `raw[.]githubusercontent[.]com` (11 publishers, enrichment): githubusercontent.com is on the allowlist (hard policy)
- `pastebin[.]com` (9 publishers, enrichment): pastebin.com is on the allowlist (hard policy)
- `webhook[.]site` (9 publishers, enrichment): sources disagree: at least one describes it as a victim or legitimate service
- `api[.]telegram[.]org` (7 publishers, enrichment): sources disagree: at least one describes it as a victim or legitimate service
- `144[.]172[.]64[.]128` (6 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service
- `gofile[.]io` (6 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service
- `google[.]com` (6 publishers, enrichment): google.com is on the allowlist (hard policy)
- `ip-api[.]com` (6 publishers, enrichment): the report describes it as a victim
- `login[.]microsoftonline[.]com` (6 publishers, enrichment): sources disagree: at least one describes it as a victim or legitimate service
- `sfrclak[.]com` (6 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service
- `t[.]me` (6 publishers, enrichment): t.me is on the allowlist (hard policy)
- `142[.]11[.]206[.]73` (5 publishers, hunting): past its 30-day blocking lifetime, counted from first publication
- `1688360[.]cc` (5 publishers, hunting): reported as payload delivery; passed every safety check
- `45[.]86[.]68[.]64` (5 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service
- `api[.]github[.]com` (5 publishers, enrichment): github.com is on the allowlist (hard policy)
- `api[.]ipify[.]org` (5 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service
- `files[.]catbox[.]moe` (5 publishers, hunting): catbox.moe is a file drop that many people use, not a server the attacker owns: hunt for it, never block it
- `ipinfo[.]io` (5 publishers, hunting): popular site (ipinfo.io is ranked #1080); often a victim, lure or abused service
- `npm-cache[.]com` (5 publishers, hunting): past its 90-day blocking lifetime, counted from first publication
- `sites[.]google[.]com` (5 publishers, enrichment): sources disagree: at least one describes it as a victim or legitimate service
- `www[.]dropbox[.]com` (5 publishers, enrichment): dropbox.com is on the allowlist (hard policy)
- `144[.]172[.]64[.]60` (4 publishers, hunting): past its 30-day blocking lifetime, counted from first publication
- `144[.]172[.]64[.]99` (4 publishers, hunting): past its 30-day blocking lifetime, counted from first publication
- `149[.]104[.]111[.]81` (4 publishers, hunting): sources disagree: at least one describes it as a victim or legitimate service

## Feed health

- Arctic Wolf: read, but none of its 10 recent articles had indicators.
- BleepingComputer: read, but none of its 15 recent articles had indicators.
- **Infoblox Threat Intel: failed, failing for 66 runs since 2026-11-06.** HTTP Error 404: Not Found
- Malwarebytes Labs: read, but none of its 20 recent articles had indicators.
- Netskope: read, but none of its 20 recent articles had indicators.
- SANS Internet Storm Center: read, but none of its 10 recent articles had indicators.
- Sucuri: read, but none of its 11 recent articles had indicators.

## How to use this

- `confident/`: validated, and corroborated or attacker-registered and current; check against your own traffic, then block. `blocking/`: validated; run in alert-only mode first. `fresh/`: the blocking domains and URLs first reported in the last 14 days, for DNS filters. `hunting/`: search logs, never block. `compromise-check/`: search DNS and proxy logs, never block; a hit on a phishing entry means a person's account to check, on a malware entry a device (see Compromise check above). Every file expires with the release.
- `domains.txt` holds registered domains: block them with their subdomains. `hosts.txt` holds exact host names, such as one tenant on a shared platform: never widen them to the parent.
- Corroboration counts independent sources: one publisher's articles count once, and an article that links to another report counts with it. Uncited copying and joint research cannot be detected.
- Evidence, reasons and source excerpts for every indicator: `indicators.json.gz`.
- Indicators in this report are defanged. The lists are not.
