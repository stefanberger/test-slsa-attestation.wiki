# gh-action-sigstore-python

Source: [https://github.com/sigstore/gh-action-sigstore-python](https://github.com/sigstore/gh-action-sigstore-python)

Verify:

```
$ python -m sigstore verify 
   identity \
   --bundle output2.sigstore.json \
   --cert-oidc-issuer 'https://token.actions.githubusercontent.com' \
   --cert-identity 'https://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15' \
   output2
OK: output2

$ python -m sigstore verify
   github \
   --bundle output2.sigstore.json \
   --cert-identity 'https://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15' \
   output2
OK: output2
```

```
$ jq .verificationMaterial.certificate.rawBytes < output2.sigstore.json | tr -d \"  | base64 -d | openssl x509 -inform der -text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            77:b2:e1:d9:19:0e:91:9f:7f:0d:b7:c1:ea:14:3d:a8:e4:a3:fa:c4
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: O=sigstore.dev, CN=sigstore-intermediate
        Validity
            Not Before: Dec  4 15:24:24 2024 GMT
            Not After : Dec  4 15:34:24 2024 GMT
        Subject:
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:89:3f:9e:50:67:54:c1:1d:5d:1b:e4:26:f4:97:
                    73:bb:5f:cb:f3:31:43:b1:1d:d1:df:99:d2:ae:30:
                    09:d8:4f:fe:9d:99:b1:cb:dc:4b:ca:e9:05:f8:7a:
                    03:e8:c2:99:95:64:8e:76:ab:d4:9b:c3:68:c6:61:
                    e0:2b:25:c5:92
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                Code Signing
            X509v3 Subject Key Identifier:
                7B:F1:8D:42:E1:3D:85:A6:00:2E:44:49:CC:90:8A:4E:4B:8A:6A:EF
            X509v3 Authority Key Identifier:
                DF:D3:E9:CF:56:24:11:96:F9:A8:D8:E9:28:55:A2:C6:2E:18:64:3F
            X509v3 Subject Alternative Name: critical
                URI:https://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15
            1.3.6.1.4.1.57264.1.1:
                https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.2:
                push
            1.3.6.1.4.1.57264.1.3:
                0c4e4209d01bc5f4bd0753072f8650bd3e2fd1b8
            1.3.6.1.4.1.57264.1.4:
                Publish
            1.3.6.1.4.1.57264.1.5:
                stefanberger/test-slsa-attestation
            1.3.6.1.4.1.57264.1.6:
                refs/tags/v0.0.15
            1.3.6.1.4.1.57264.1.8:
                .+https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.9:
                .ehttps://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15
            1.3.6.1.4.1.57264.1.10:
                .(0c4e4209d01bc5f4bd0753072f8650bd3e2fd1b8
            1.3.6.1.4.1.57264.1.11:
github-hosted   .
            1.3.6.1.4.1.57264.1.12:
                .5https://github.com/stefanberger/test-slsa-attestation
            1.3.6.1.4.1.57264.1.13:
                .(0c4e4209d01bc5f4bd0753072f8650bd3e2fd1b8
            1.3.6.1.4.1.57264.1.14:
                ..refs/tags/v0.0.15
            1.3.6.1.4.1.57264.1.15:
                ..891170319
            1.3.6.1.4.1.57264.1.16:
                ..https://github.com/stefanberger
            1.3.6.1.4.1.57264.1.17:
                ..1873348
            1.3.6.1.4.1.57264.1.18:
                .ehttps://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15
            1.3.6.1.4.1.57264.1.19:
                .(0c4e4209d01bc5f4bd0753072f8650bd3e2fd1b8
            1.3.6.1.4.1.57264.1.20:
                ..push
            1.3.6.1.4.1.57264.1.21:
                .Yhttps://github.com/stefanberger/test-slsa-attestation/actions/runs/12162860492/attempts/1
            1.3.6.1.4.1.57264.1.22:
                ..public
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : DD:3D:30:6A:C6:C7:11:32:63:19:1E:1C:99:67:37:02:
                                A2:4A:5E:B8:DE:3C:AD:FF:87:8A:72:80:2F:29:EE:8E
                    Timestamp : Dec  4 15:24:24.813 2024 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:21:00:B6:CA:70:25:98:61:A5:83:48:FA:26:
                                03:E8:F2:49:D6:3B:1B:D2:A8:7D:3C:0D:C6:D8:75:3E:
                                DC:4E:30:2A:25:02:20:58:B9:73:FF:F7:DF:B0:26:0F:
                                84:B1:F4:7E:83:9A:07:F0:C8:0A:66:AD:27:CA:29:5B:
                                D1:7C:87:2F:3C:4D:18
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:66:02:31:00:a3:f3:0f:cf:cf:97:e2:91:ad:48:ac:a3:d1:
        a5:25:7e:de:b4:98:03:e0:3b:3d:6b:d9:4a:98:2f:02:ff:a0:
        b8:da:23:7b:06:53:a8:3e:13:bd:43:e9:e3:f1:11:9a:33:02:
        31:00:c4:dc:16:31:da:b2:97:56:3b:dd:eb:c3:26:45:48:63:
        4c:b8:75:cb:ab:fa:ac:0b:b7:26:6f:b8:a4:9c:09:43:58:ea:
        ba:b1:ad:56:b2:60:2a:5e:3d:1d:7c:eb:a0:04
-----BEGIN CERTIFICATE-----
MIIHGDCCBp2gAwIBAgIUd7Lh2RkOkZ9/DbfB6hQ9qOSj+sQwCgYIKoZIzj0EAwMw
NzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRl
cm1lZGlhdGUwHhcNMjQxMjA0MTUyNDI0WhcNMjQxMjA0MTUzNDI0WjAAMFkwEwYH
KoZIzj0CAQYIKoZIzj0DAQcDQgAEiT+eUGdUwR1dG+Qm9Jdzu1/L8zFDsR3R35nS
rjAJ2E/+nZmxy9xLyukF+HoD6MKZlWSOdqvUm8NoxmHgKyXFkqOCBbwwggW4MA4G
A1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAdBgNVHQ4EFgQUe/GN
QuE9haYALkRJzJCKTkuKau8wHwYDVR0jBBgwFoAU39Ppz1YkEZb5qNjpKFWixi4Y
ZD8wcwYDVR0RAQH/BGkwZ4ZlaHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdl
ci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vLmdpdGh1Yi93b3JrZmxvd3MvcHVibGlz
aC55bWxAcmVmcy90YWdzL3YwLjAuMTUwOQYKKwYBBAGDvzABAQQraHR0cHM6Ly90
b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50LmNvbTASBgorBgEEAYO/MAEC
BARwdXNoMDYGCisGAQQBg78wAQMEKDBjNGU0MjA5ZDAxYmM1ZjRiZDA3NTMwNzJm
ODY1MGJkM2UyZmQxYjgwFQYKKwYBBAGDvzABBAQHUHVibGlzaDAwBgorBgEEAYO/
MAEFBCJzdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uMB8GCisGAQQB
g78wAQYEEXJlZnMvdGFncy92MC4wLjE1MDsGCisGAQQBg78wAQgELQwraHR0cHM6
Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50LmNvbTB1BgorBgEEAYO/
MAEJBGcMZWh0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNh
LWF0dGVzdGF0aW9uLy5naXRodWIvd29ya2Zsb3dzL3B1Ymxpc2gueW1sQHJlZnMv
dGFncy92MC4wLjE1MDgGCisGAQQBg78wAQoEKgwoMGM0ZTQyMDlkMDFiYzVmNGJk
MDc1MzA3MmY4NjUwYmQzZTJmZDFiODAdBgorBgEEAYO/MAELBA8MDWdpdGh1Yi1o
b3N0ZWQwRQYKKwYBBAGDvzABDAQ3DDVodHRwczovL2dpdGh1Yi5jb20vc3RlZmFu
YmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbjA4BgorBgEEAYO/MAENBCoMKDBj
NGU0MjA5ZDAxYmM1ZjRiZDA3NTMwNzJmODY1MGJkM2UyZmQxYjgwIQYKKwYBBAGD
vzABDgQTDBFyZWZzL3RhZ3MvdjAuMC4xNTAZBgorBgEEAYO/MAEPBAsMCTg5MTE3
MDMxOTAvBgorBgEEAYO/MAEQBCEMH2h0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5i
ZXJnZXIwFwYKKwYBBAGDvzABEQQJDAcxODczMzQ4MHUGCisGAQQBg78wARIEZwxl
aHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0
YXRpb24vLmdpdGh1Yi93b3JrZmxvd3MvcHVibGlzaC55bWxAcmVmcy90YWdzL3Yw
LjAuMTUwOAYKKwYBBAGDvzABEwQqDCgwYzRlNDIwOWQwMWJjNWY0YmQwNzUzMDcy
Zjg2NTBiZDNlMmZkMWI4MBQGCisGAQQBg78wARQEBgwEcHVzaDBpBgorBgEEAYO/
MAEVBFsMWWh0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNh
LWF0dGVzdGF0aW9uL2FjdGlvbnMvcnVucy8xMjE2Mjg2MDQ5Mi9hdHRlbXB0cy8x
MBYGCisGAQQBg78wARYECAwGcHVibGljMIGKBgorBgEEAdZ5AgQCBHwEegB4AHYA
3T0wasbHETJjGR4cmWc3AqJKXrjePK3/h4pygC8p7o4AAAGTkkW/bQAABAMARzBF
AiEAtspwJZhhpYNI+iYD6PJJ1jsb0qh9PA3G2HU+3E4wKiUCIFi5c//337AmD4Sx
9H6DmgfwyApmrSfKKVvRfIcvPE0YMAoGCCqGSM49BAMDA2kAMGYCMQCj8w/Pz5fi
ka1IrKPRpSV+3rSYA+A7PWvZSpgvAv+guNojewZTqD4TvUPp4/ERmjMCMQDE3BYx
2rKXVjvd68MmRUhjTLh1y6v6rAu3Jm+4pJwJQ1jqurGtVrJgKl49HXzroAQ=
-----END CERTIFICATE-----

```

The additional OIDs found in the certificate are described [here](https://github.com/sigstore/fulcio/blob/main/docs/oid-info.md#136141572641--fulcio)

```
$ jq < output2.sigstore.json
{
  "mediaType": "application/vnd.dev.sigstore.bundle.v0.3+json",
  "verificationMaterial": {
    "certificate": {
      "rawBytes": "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"
    },
    "tlogEntries": [
      {
        "logIndex": "153346039",
        "logId": {
          "keyId": "wNI9atQGlz+VWfO6LRygH4QUfY/8W4RFwiT5i5WRgB0="
        },
        "kindVersion": {
          "kind": "hashedrekord",
          "version": "0.0.1"
        },
        "integratedTime": "1733325865",
        "inclusionPromise": {
          "signedEntryTimestamp": "MEQCIEbZTIXiwgMtNX2S/Rs2a+0vdRGhpmtbT0aJzX6dKvR0AiAsJGhvJij7BeSxvQfYGj83eUOOmcFuLg1RqgvVh3SdqQ=="
        },
        "inclusionProof": {
          "logIndex": "31441777",
          "rootHash": "vbz2FIRkEDzrcbzrD4QyM4F7SRmG2cJPTqY7jDTMiKk=",
          "treeSize": "31441779",
          "hashes": [
            "B26AQ8A7dsIhsHL4RHrb18O1otwncqvfbXOffj+DG3M=",
            "zX7IwQ72/pkm8SqDgTcAOiLGhcqAw27ZPVC1dN/m0aM=",
            "0glwHQDoa8ho52EHFuDG01PIwE/FJb7fqzvlJOR6HKQ=",
            "M6GTQtOcLv3nGW45qRtfBR1xH96F81NisfmPGatiE58=",
            "4MYgzOG/zmRm6wzA50tuzfxPBRp4Qp9060lUlaHl0PE=",
            "A6u1NNy3yEJNqfJ2eqN1A5KwzTsEyLVdMJoL6jT9pt4=",
            "T8BBog9fkaIyeooqYUA2UrfV5Y3mZ9sHMnuH4knK8ts=",
            "TmLyJgk1WTXmTzM2KiYDh/sSVB9NEVh/4hsFarBtzVw=",
            "1fmvhz7XQXuK6QFv0an3+0dGYxzG/J35uMAtcN3nzeU=",
            "LthtVTD8A01KBcGVuFcE1B3cOlRH7B24Uk+fWse6MLc=",
            "QbcIOFpoqMhLawqptVLPBBXop+SBp8zkhmyp2pzL7Jg=",
            "u+yWmGIR6sAH32wiSy22mz1Yf+jfPdBTjFbyRISuTZw=",
            "3eFC7Gp4fWecybDOAw9uUTrM1xB7YRYRAGsfYkiQbV8=",
            "1uKk2qjOliHMiTk906jrchP8mXWsRG8apaU1sa0lfh0=",
            "oOecFfN3YqDOkbijS/ej1WF5Da/Gt/AZNhbwE9uoOE8=",
            "4lUF0YOu9XkIDXKXA0wMSzd6VeDY3TZAgmoOeWmS2+Y=",
            "gf+9m552B3PnkWnO0o4KdVvjcT3WVHLrCbf1DoVYKFw="
          ],
          "checkpoint": {
            "envelope": "rekor.sigstore.dev - 1193050959916656506\n31441779\nvbz2FIRkEDzrcbzrD4QyM4F7SRmG2cJPTqY7jDTMiKk=\n\n— rekor.sigstore.dev wNI9ajBFAiBkBaKwElqEwZQgD305D/Svy9HQZtzB6k8epTZkKhJEdgIhAK0yxi3U4S3msZSr2OGYINPqMlRhlxLrXuXC5ReNisAS\n"
          }
        },
        "canonicalizedBody": "eyJhcGlWZXJzaW9uIjoiMC4wLjEiLCJraW5kIjoiaGFzaGVkcmVrb3JkIiwic3BlYyI6eyJkYXRhIjp7Imhhc2giOnsiYWxnb3JpdGhtIjoic2hhMjU2IiwidmFsdWUiOiIzNmJiZTUwZWQ5Njg0MWQxMDQ0M2JjYjY3MGQ2NTU0ZjBhMzRiNzYxYmU2N2VjOWM0YThhZDJjMGM0NGNhNDJjIn19LCJzaWduYXR1cmUiOnsiY29udGVudCI6Ik1FUUNJQXo4YWpKa0VheUlBK0kwbW1XbVh1dk9jNVlBR3VJS0tyWnB0cU9OVlEzdkFpQWxyZ1V6dVU3NmlHNDY5b1daSnJRT0UxSVNUdmVtTEtHWjI4V0pTOGQxNUE9PSIsInB1YmxpY0tleSI6eyJjb250ZW50IjoiTFMwdExTMUNSVWRKVGlCRFJWSlVTVVpKUTBGVVJTMHRMUzB0Q2sxSlNVaEhSRU5EUW5BeVowRjNTVUpCWjBsVlpEZE1hREpTYTA5cldqa3ZSR0ptUWpab1VUbHhUMU5xSzNOUmQwTm5XVWxMYjFwSmVtb3dSVUYzVFhjS1RucEZWazFDVFVkQk1WVkZRMmhOVFdNeWJHNWpNMUoyWTIxVmRWcEhWakpOVWpSM1NFRlpSRlpSVVVSRmVGWjZZVmRrZW1SSE9YbGFVekZ3WW01U2JBcGpiVEZzV2tkc2FHUkhWWGRJYUdOT1RXcFJlRTFxUVRCTlZGVjVUa1JKTUZkb1kwNU5hbEY0VFdwQk1FMVVWWHBPUkVrd1YycEJRVTFHYTNkRmQxbElDa3R2V2tsNmFqQkRRVkZaU1V0dldrbDZhakJFUVZGalJGRm5RVVZwVkN0bFZVZGtWWGRTTVdSSEsxRnRPVXBrZW5VeEwwdzRla1pFYzFJelVqTTFibE1LY21wQlNqSkZMeXR1V20xNGVUbDRUSGwxYTBZclNHOUVOazFMV214WFUwOWtjWFpWYlRoT2IzaHRTR2RMZVZoR2EzRlBRMEppZDNkbloxYzBUVUUwUndwQk1WVmtSSGRGUWk5M1VVVkJkMGxJWjBSQlZFSm5UbFpJVTFWRlJFUkJTMEpuWjNKQ1owVkdRbEZqUkVGNlFXUkNaMDVXU0ZFMFJVWm5VVlZsTDBkT0NsRjFSVGxvWVZsQlRHdFNTbnBLUTB0VWEzVkxZWFU0ZDBoM1dVUldVakJxUWtKbmQwWnZRVlV6T1ZCd2VqRlphMFZhWWpWeFRtcHdTMFpYYVhocE5Ga0tXa1E0ZDJOM1dVUldVakJTUVZGSUwwSkhhM2RhTkZwc1lVaFNNR05JVFRaTWVUbHVZVmhTYjJSWFNYVlpNamwwVEROT01GcFhXbWhpYlVwc1kyMWtiQXBqYVRrd1dsaE9NRXhZVG5Oak1rVjBXVmhTTUZwWVRqQlpXRkp3WWpJMGRreHRaSEJrUjJneFdXazVNMkl6U25KYWJYaDJaRE5OZG1OSVZtbGlSMng2Q21GRE5UVmlWM2hCWTIxV2JXTjVPVEJaVjJSNlRETlpkMHhxUVhWTlZGVjNUMUZaUzB0M1dVSkNRVWRFZG5wQlFrRlJVWEpoU0ZJd1kwaE5Oa3g1T1RBS1lqSjBiR0pwTldoWk0xSndZakkxZWt4dFpIQmtSMmd4V1c1V2VscFlTbXBpTWpVd1dsYzFNRXh0VG5aaVZFRlRRbWR2Y2tKblJVVkJXVTh2VFVGRlF3cENRVkozWkZoT2IwMUVXVWREYVhOSFFWRlJRbWMzT0hkQlVVMUZTMFJDYWs1SFZUQk5ha0UxV2tSQmVGbHRUVEZhYWxKcFdrUkJNMDVVVFhkT2VrcHRDazlFV1RGTlIwcHJUVEpWZVZwdFVYaFphbWQzUmxGWlMwdDNXVUpDUVVkRWRucEJRa0pCVVVoVlNGWnBZa2RzZW1GRVFYZENaMjl5UW1kRlJVRlpUeThLVFVGRlJrSkRTbnBrUjFadFdWYzFhVnBZU201YVdFbDJaRWRXZW1SRE1YcGlTRTVvVEZkR01HUkhWbnBrUjBZd1lWYzVkVTFDT0VkRGFYTkhRVkZSUWdwbk56aDNRVkZaUlVWWVNteGFiazEyWkVkR2JtTjVPVEpOUXpSM1RHcEZNVTFFYzBkRGFYTkhRVkZSUW1jM09IZEJVV2RGVEZGM2NtRklVakJqU0UwMkNreDVPVEJpTW5Sc1ltazFhRmt6VW5CaU1qVjZURzFrY0dSSGFERlpibFo2V2xoS2FtSXlOVEJhVnpVd1RHMU9kbUpVUWpGQ1oyOXlRbWRGUlVGWlR5OEtUVUZGU2tKSFkwMWFWMmd3WkVoQ2VrOXBPSFphTW13d1lVaFdhVXh0VG5aaVV6bDZaRWRXYlZsWE5XbGFXRXB1V2xoSmRtUkhWbnBrUXpGNllraE9hQXBNVjBZd1pFZFdlbVJIUmpCaFZ6bDFUSGsxYm1GWVVtOWtWMGwyWkRJNWVXRXlXbk5pTTJSNlRETkNNVmx0ZUhCak1tZDFaVmN4YzFGSVNteGFiazEyQ21SSFJtNWplVGt5VFVNMGQweHFSVEZOUkdkSFEybHpSMEZSVVVKbk56aDNRVkZ2UlV0bmQyOU5SMDB3V2xSUmVVMUViR3ROUkVacFdYcFdiVTVIU21zS1RVUmpNVTE2UVROTmJWazBUbXBWZDFsdFVYcGFWRXB0V2tSR2FVOUVRV1JDWjI5eVFtZEZSVUZaVHk5TlFVVk1Ra0U0VFVSWFpIQmtSMmd4V1dreGJ3cGlNMDR3V2xkUmQxSlJXVXRMZDFsQ1FrRkhSSFo2UVVKRVFWRXpSRVJXYjJSSVVuZGplbTkyVERKa2NHUkhhREZaYVRWcVlqSXdkbU16VW14YWJVWjFDbGx0Vm5sYU1sWjVURE5TYkdNelVYUmpNbmg2V1ZNeGFHUklVbXhqTTFKb1pFZHNkbUpxUVRSQ1oyOXlRbWRGUlVGWlR5OU5RVVZPUWtOdlRVdEVRbW9LVGtkVk1FMXFRVFZhUkVGNFdXMU5NVnBxVW1sYVJFRXpUbFJOZDA1NlNtMVBSRmt4VFVkS2EwMHlWWGxhYlZGNFdXcG5kMGxSV1V0TGQxbENRa0ZIUkFwMmVrRkNSR2RSVkVSQ1JubGFWMXA2VEROU2FGb3pUWFprYWtGMVRVTTBlRTVVUVZwQ1oyOXlRbWRGUlVGWlR5OU5RVVZRUWtGelRVTlVaelZOVkVVekNrMUVUWGhQVkVGMlFtZHZja0puUlVWQldVOHZUVUZGVVVKRFJVMUlNbWd3WkVoQ2VrOXBPSFphTW13d1lVaFdhVXh0VG5aaVV6bDZaRWRXYlZsWE5Xa0tXbGhLYmxwWVNYZEdkMWxMUzNkWlFrSkJSMFIyZWtGQ1JWRlJTa1JCWTNoUFJHTjZUWHBSTkUxSVZVZERhWE5IUVZGUlFtYzNPSGRCVWtsRlduZDRiQXBoU0ZJd1kwaE5Oa3g1T1c1aFdGSnZaRmRKZFZreU9YUk1NMDR3V2xkYWFHSnRTbXhqYldSc1kyazVNRnBZVGpCTVdFNXpZekpGZEZsWVVqQmFXRTR3Q2xsWVVuQmlNalIyVEcxa2NHUkhhREZaYVRrellqTktjbHB0ZUhaa00wMTJZMGhXYVdKSGJIcGhRelUxWWxkNFFXTnRWbTFqZVRrd1dWZGtla3d6V1hjS1RHcEJkVTFVVlhkUFFWbExTM2RaUWtKQlIwUjJla0ZDUlhkUmNVUkRaM2RaZWxKc1RrUkpkMDlYVVhkTlYwcHFUbGRaTUZsdFVYZE9lbFY2VFVSamVRcGFhbWN5VGxSQ2FWcEVUbXhOYlZwclRWZEpORTFDVVVkRGFYTkhRVkZSUW1jM09IZEJVbEZGUW1kM1JXTklWbnBoUkVKd1FtZHZja0puUlVWQldVOHZDazFCUlZaQ1JuTk5WMWRvTUdSSVFucFBhVGgyV2pKc01HRklWbWxNYlU1MllsTTVlbVJIVm0xWlZ6VnBXbGhLYmxwWVNYWmtSMVo2WkVNeGVtSklUbWdLVEZkR01HUkhWbnBrUjBZd1lWYzVkVXd5Um1wa1IyeDJZbTVOZG1OdVZuVmplVGg0VFdwRk1rMXFaekpOUkZFMVRXazVhR1JJVW14aVdFSXdZM2s0ZUFwTlFsbEhRMmx6UjBGUlVVSm5OemgzUVZKWlJVTkJkMGRqU0ZacFlrZHNhazFKUjB0Q1oyOXlRbWRGUlVGa1dqVkJaMUZEUWtoM1JXVm5RalJCU0ZsQkNqTlVNSGRoYzJKSVJWUktha2RTTkdOdFYyTXpRWEZLUzFoeWFtVlFTek12YURSd2VXZERPSEEzYnpSQlFVRkhWR3RyVnk5aVVVRkJRa0ZOUVZKNlFrWUtRV2xGUVhSemNIZEtXbWhvY0ZsT1NTdHBXVVEyVUVwS01XcHpZakJ4YURsUVFUTkhNa2hWS3pORk5IZExhVlZEU1VacE5XTXZMek16TjBGdFJEUlRlQW81U0RaRWJXZG1kM2xCY0cxeVUyWkxTMVoyVW1aSlkzWlFSVEJaVFVGdlIwTkRjVWRUVFRRNVFrRk5SRUV5YTBGTlIxbERUVkZEYWpoM0wxQjZOV1pwQ210aE1VbHlTMUJTY0ZOV0t6TnlVMWxCSzBFM1VGZDJXbE53WjNaQmRpdG5kVTV2YW1WM1dsUnhSRFJVZGxWUWNEUXZSVkp0YWsxRFRWRkVSVE5DV1hnS01uSkxXRlpxZG1RMk9FMXRVbFZvYWxSTWFERjVOblkyY2tGMU0wcHRLelJ3U25kS1VURnFjWFZ5UjNSV2NrcG5TMncwT1VoWWVuSnZRVkU5Q2kwdExTMHRSVTVFSUVORlVsUkpSa2xEUVZSRkxTMHRMUzBLIn19fX0="
      }
    ]
  },
  "messageSignature": {
    "messageDigest": {
      "algorithm": "SHA2_256",
      "digest": "NrvlDtloQdEEQ7y2cNZVTwo0t2G+Z+ycSorSwMRMpCw="
    },
    "signature": "MEQCIAz8ajJkEayIA+I0mmWmXuvOc5YAGuIKKrZptqONVQ3vAiAlrgUzuU76iG469oWZJrQOE1ISTvemLKGZ28WJS8d15A=="
  }
}

```