# Firmware list

Every file in the maker's firmware list, as I downloaded and checked it on **2026-12-24**.
Source: `https://diykey-1426533931.cos.ap-guangzhou.myqcloud.com/firmware_manifest.json`
(the same list the official WeChat mini-program uses). The app downloads from there; it doesn't ship these files.

- **Names**: the maker renamed its files in December 2026. `(261030-B)` is a build label (it looks like a date) and a letter.
  On HBTR files, A is the batch that used to be called 2025 and B the one called 2026.
- **Formerly**: the name of the byte-identical file in my 2026-11-03 list. “new” = the contents weren't in that list.
- **Size** and **SHA-256**: of the file actually served.
- **Batch**: the batch key in the file header (offset `0x1E`): `D9EE331E6B04` = A (2025), `7E2B167668E0` = B (2026). A remote refuses a file with the other batch's key ("key mismatch") and nothing is installed.
- The list's `version` field is `v1.0.0` and its `date` is 2026-12-24 for every file, so neither is shown.
- “小键长按5秒重置蓝牙” = hold the small button 5 s to reset Bluetooth. “小键长按锁屏” = hold the small button to lock the screen.
- The app has these hashes built in (`zl/verified.json`). If the maker replaces a file, the app still installs it and notes the difference in the Technical log.

To check a file yourself: `shasum -a 256 <file>`.


## HBTR001 · Mini

| File | Size (bytes) | Batch | Formerly | Notes |
|---|---:|---|---|---|
| `HBTR001 小键长按5秒重置蓝牙 (260803-A).fot` | 93,696 | A (2025) | `HBTR001-2025-长按小按键5秒重置蓝牙.fot` | Android reader edition (Boox, iReader, Hanvon, Bigme, Hisense…, Android phones). Not Kindle, Xteink or iOS |
| `HBTR001 小键长按5秒重置蓝牙 (260803-B).fot` | 93,696 | B (2026) | `HBTR001-2026-长按小按键5秒重置蓝牙.fot` | Android reader edition (Boox, iReader, Hanvon, Bigme, Hisense…, Android phones). Not Kindle, Xteink or iOS |
| `HBTR001-E (261030-A).fot` | 95,232 | A (2025) | `HBTR001-E-2025(10.30).fot` | Kindle edition |
| `HBTR001-E (261030-B).fot` | 95,232 | B (2026) | `HBTR001-E-2026(10.30).fot` | Kindle edition |
| `HBTR001-K 小键长按5秒重置蓝牙 (260803-A).fot` | 94,208 | A (2025) | `HBTR001-K-2025-长按小按键5秒重置蓝牙.fot` | Kobo edition |
| `HBTR001-K 小键长按5秒重置蓝牙 (260803-B).fot` | 94,208 | B (2026) | `HBTR001-K-2026-长按小按键5秒重置蓝牙.fot` | Kobo edition |
| `HBTR001-K 小键长按锁屏 (260806-A).fot` | 93,696 | A (2025) | `HBTR001-K-2025-长按小按键锁屏.fot` | Kobo edition |
| `HBTR001-K 小键长按锁屏 (260806-B).fot` | 93,696 | B (2026) | `HBTR001-K-2026-长按小按键锁屏.fot` | Kobo edition |
| `HBTR001-XT 小键长按5秒重置蓝牙 (260803-A).fot` | 97,280 | A (2025) | `HBTR001-XT-2025-长按小按键5秒重置蓝牙.fot` | Xteink (阅星瞳) edition. Not for the Xteink-only `XT01` remote |
| `HBTR001-XT 小键长按5秒重置蓝牙 (260803-B).fot` | 97,280 | B (2026) | `HBTR001-XT-2026-长按小按键5秒重置蓝牙.fot` | Xteink (阅星瞳) edition. Not for the Xteink-only `XT01` remote |

<details><summary>SHA-256</summary>

```
2caa767b467d2c9085de76a1b854025adbd1f63a7d1214b75a629e3a8f7e86ca  HBTR001 小键长按5秒重置蓝牙 (260803-A).fot
c0ee50c5cb35a1b201d3dce5cc07426f36604c72add5c187c9962545de47244c  HBTR001 小键长按5秒重置蓝牙 (260803-B).fot
83235b6b6d1a9117dfedf966ea31a7039f5c69d23fe9b41d80f97209ce5642ae  HBTR001-E (261030-A).fot
8e2aac45d05b86fc6ad126b3ba762cb1c6aebcd4b869641cf5829e568a827f37  HBTR001-E (261030-B).fot
e49b6426cc5990993bc6f86f7d1fb50f364de6a0c192c70678e65f54cc6e939c  HBTR001-K 小键长按5秒重置蓝牙 (260803-A).fot
ea1e53500191502d9ab174c532ea146c62de23e928a4f8f58b1dadbe7c4e4a4c  HBTR001-K 小键长按5秒重置蓝牙 (260803-B).fot
3acafdbc0a07c3d08d57d0dd9f3b1981b29b3d577dd6a1ce89115b204cbf4f3d  HBTR001-K 小键长按锁屏 (260806-A).fot
c089d0ed65779d1ef140fd1fc1070dd48a55a82b140d0c3f1c2c9606f161b996  HBTR001-K 小键长按锁屏 (260806-B).fot
c5f710dda5f3b95cc7aa514253da65d4e9b0ff81fdded131b2651d11b9dd38e0  HBTR001-XT 小键长按5秒重置蓝牙 (260803-A).fot
836cc2f27c92dba023b230686ad5d1e021fc67245068ff0ebbbe75ddeac086de  HBTR001-XT 小键长按5秒重置蓝牙 (260803-B).fot
```

</details>

## HBTR002 · Ergo

| File | Size (bytes) | Batch | Formerly | Notes |
|---|---:|---|---|---|
| `HBTR002-E (261201-B).fot` | 97,792 | B (2026) | new | Kindle edition. B only |
| `HBTR002-KD (261205-B).fot` | 94,208 | B (2026) | new | iFlytek (讯飞) edition. B only |
| `HBTR002-X (261224-A).fot` | 100,864 | A (2025) | new | Phone & tablet edition: ↕ short-video swipes, ⇄ reading swipes, volume |
| `HBTR002-X (261224-B).fot` | 100,864 | B (2026) | new | Phone & tablet edition: ↕ short-video swipes, ⇄ reading swipes, volume |
| `HBTR002-XKE (261212-B).fot` | 96,768 | B (2026) | new | 3 modes: Kindle, Kobo, Android readers. B only |
| `HBTR002-XTE (261030-A).fot` | 97,280 | A (2025) | `HBTR002-XTE-2025(10.30).fot` | 3 modes: ↕ Kindle, ↔ Xteink, volume = Android readers |
| `HBTR002-XTE (261030-B).fot` | 97,280 | B (2026) | `HBTR002-XTE-2026(10.30).fot` | 3 modes: ↕ Kindle, ↔ Xteink, volume = Android readers |

<details><summary>SHA-256</summary>

```
1e5b6deeb106f8577ad58a915e82966f9ca4301d0344416665cc6716f4184fd7  HBTR002-E (261201-B).fot
3cfb60b8a296de9f973fca884be12a97e61c25bcd8684577fb000e11f813ccb8  HBTR002-KD (261205-B).fot
03047c3aca154c40de3f62f77fd0d5b224164aa687ca6674ff7ea8a203a7b530  HBTR002-X (261224-A).fot
a9bd05af50db311568e1d41226ff882b7ed1ce9840b6ef1a9c5b5c243ec568f1  HBTR002-X (261224-B).fot
6e5b7886f7661ceec7127c00dcdebab6efd6a80ad711583615ce3532b85f1e9e  HBTR002-XKE (261212-B).fot
bc4d715c098ae728a721605df0e6c246d529f1ddbf755605aacb5b9a27dc3d8a  HBTR002-XTE (261030-A).fot
bdf94acacbd543f5a72c79e86ccc7b2ab7c73a7a6decdaede0ae105c1a5f6d12  HBTR002-XTE (261030-B).fot
```

</details>

## HBTR003 · Keycap

| File | Size (bytes) | Batch | Formerly | Notes |
|---|---:|---|---|---|
| `HBTR003-E (261201-B).fot` | 97,280 | B (2026) | new | Kindle edition. B only |
| `HBTR003-KD (261205-B).fot` | 98,304 | B (2026) | new | iFlytek (讯飞) edition. B only |
| `HBTR003-X (261104-A).fot` | 101,376 | A (2025) | new | Phone & tablet edition. The A and B files are different builds |
| `HBTR003-X (261129-B).fot` | 101,376 | B (2026) | new | Phone & tablet edition. The A and B files are different builds |
| `HBTR003-XTE (261030-A).fot` | 96,768 | A (2025) | `HBTR003-XTE-2025(10.30).fot` | 3 modes: ↕ Kindle, ↔ Xteink, volume = Android readers |
| `HBTR003-XTE (261030-B).fot` | 96,768 | B (2026) | `HBTR003-XTE-2026(10.30).fot` | 3 modes: ↕ Kindle, ↔ Xteink, volume = Android readers |

<details><summary>SHA-256</summary>

```
f0357191c19fc91fd4e4890e8a160d862d26601be1908ba191a020bf80423495  HBTR003-E (261201-B).fot
c6447a6e727d01b86b7820a2f42e1545c2fd68ffcc47694267f9faaf190e3887  HBTR003-KD (261205-B).fot
b0c474841decbddf8c62ea77942a93f72da663bfab3101c7b193198ccfae5e71  HBTR003-X (261104-A).fot
ae42a75c608c6ede50fefadf0364824eb04c9186c9708c1905460c690b850162  HBTR003-X (261129-B).fot
9de15bdd77cea8d6900c7d54b2166ca64467de000d6806751ef89edca395fd53  HBTR003-XTE (261030-A).fot
bc48a76c0580d0ce48b43c9ca62d00c96e201761b4e561c92327e92cbc69de31  HBTR003-XTE (261030-B).fot
```

</details>

## Smart 1 (the maker's 3-key keycap remote; this app doesn't support it yet)

| File | Size (bytes) | Batch | Formerly | Notes |
|---|---:|---|---|---|
| `Smart 1-EMM (261104-A).fot` | 100,352 | other (`4F4FDD6309BB`) | new |  |
| `Smart 1-EMM (261104-B).fot` | 100,352 | other (`4F4FDD6309BB`) | new |  |
| `Smart 1-EMP P档Kindle版 (261109-A).fot` | 100,864 | other (`4F4FDD6309BB`) | new |  |
| `Smart 1-EMP P档Kindle版 (261109-B).fot` | 103,936 | other (`4F4FDD6309BB`) | new |  |
| `Smart 1-EMP P档电脑版 (261104-A).fot` | 101,376 | other (`4F4FDD6309BB`) | new |  |
| `Smart 1-EMP P档电脑版 (261104-B).fot` | 103,936 | other (`4F4FDD6309BB`) | new |  |

<details><summary>SHA-256</summary>

```
5d142e6445d4ba8735d199d660cbabc7047a6f2d80937a49c07e1d07be7a5827  Smart 1-EMM (261104-A).fot
bec6c78e77adde781f7bfee4ef59ba8cbd5da9db94b29eaa2461420c62fb1939  Smart 1-EMM (261104-B).fot
deb07c0ee473c939d3fad707bf7cbb7be049208f9735ccc28f3456cfc39f2567  Smart 1-EMP P档Kindle版 (261109-A).fot
efa3737e0bf22652485657bc0b8d08def6fb0135bfbcd3fec3cab2f81e8a7ef8  Smart 1-EMP P档Kindle版 (261109-B).fot
1c85d4667cdb95a2d66b2215713c4bceca49bcde0e1ed7eb54159cc7b427d8af  Smart 1-EMP P档电脑版 (261104-A).fot
dc79f5ca489481a695e52392da6e86eae56b4b4a3e9a12d864489d58884036b3  Smart 1-EMP P档电脑版 (261104-B).fot
```

</details>
