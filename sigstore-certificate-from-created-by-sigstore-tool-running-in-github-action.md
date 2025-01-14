# sigstore tool

Source: [https://github.com/sigstore/sigstore-python](https://github.com/sigstore/sigstore-python)

## Verify:

```
$ python -m sigstore verify \
  identity \
  --bundle output2.sigstore-plain.json \
  --cert-oidc-issuer 'https://token.actions.githubusercontent.com' \
  --cert-identity 'https://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15' \
  output2
OK: output2

$ python -m sigstore verify \
  github \
  --bundle output2.sigstore-plain.json \
  --cert-identity 'https://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.15' \
  output2
OK: output2
```

```
$ jq .verificationMaterial.certificate.rawBytes < output2.sigstore-plain.json  | tr -d \" | base64 -d | openssl x509 -inform der -text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            0f:c5:c4:f4:80:d7:ed:19:e2:f6:4c:7a:7c:08:ec:78:4f:99:b0:b2
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: O=sigstore.dev, CN=sigstore-intermediate
        Validity
            Not Before: Dec  4 15:24:28 2024 GMT
            Not After : Dec  4 15:34:28 2024 GMT
        Subject:
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:cb:ba:c5:de:69:b7:d1:c3:a3:29:1b:70:e8:ce:
                    f0:0c:93:9d:5e:c9:84:4e:66:db:44:30:22:96:c1:
                    9a:9b:73:df:0e:2d:20:d3:21:b1:50:0a:18:e3:70:
                    db:0c:d9:40:0f:46:33:39:00:6a:ef:28:83:37:43:
                    74:70:55:4a:a3
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                Code Signing
            X509v3 Subject Key Identifier:
                CB:81:8F:9A:F4:5B:20:93:94:7E:4B:D1:26:56:1E:AE:3D:FE:DB:6E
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
                    Timestamp : Dec  4 15:24:28.593 2024 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:62:66:B0:A7:C1:A0:36:30:93:A3:32:44:
                                D9:C8:F9:3B:CA:83:5E:CC:8D:56:3E:83:59:7D:5B:8E:
                                57:FC:2A:33:02:21:00:99:C1:04:CB:0C:C9:F1:2C:C3:
                                4E:54:60:D5:BE:35:C1:E0:E1:94:C3:D3:5A:C6:10:94:
                                69:F1:C9:CF:89:E0:DC
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:65:02:31:00:f2:0d:df:88:4b:b6:b5:02:2e:c4:ee:73:5d:
        23:a3:90:92:cc:19:5f:be:d2:27:20:ae:41:a9:2d:34:e5:48:
        05:31:2e:24:53:c1:30:20:c4:1f:60:1f:0d:f0:d7:2f:73:02:
        30:7d:18:41:1e:a7:24:8b:ae:6d:aa:9f:8e:ba:50:fb:f9:5e:
        f3:14:1f:4d:0a:19:a5:ac:3f:f9:f4:6d:8a:2a:56:93:7c:06:
        5c:66:1e:b1:8f:d5:79:6e:59:52:1f:15:cf
-----BEGIN CERTIFICATE-----
MIIHFzCCBp2gAwIBAgIUD8XE9IDX7Rni9kx6fAjseE+ZsLIwCgYIKoZIzj0EAwMw
NzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRl
cm1lZGlhdGUwHhcNMjQxMjA0MTUyNDI4WhcNMjQxMjA0MTUzNDI4WjAAMFkwEwYH
KoZIzj0CAQYIKoZIzj0DAQcDQgAEy7rF3mm30cOjKRtw6M7wDJOdXsmETmbbRDAi
lsGam3PfDi0g0yGxUAoY43DbDNlAD0YzOQBq7yiDN0N0cFVKo6OCBbwwggW4MA4G
A1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAdBgNVHQ4EFgQUy4GP
mvRbIJOUfkvRJlYerj3+224wHwYDVR0jBBgwFoAU39Ppz1YkEZb5qNjpKFWixi4Y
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
3T0wasbHETJjGR4cmWc3AqJKXrjePK3/h4pygC8p7o4AAAGTkkXOMQAABAMARzBF
AiBiZrCnwaA2MJOjMkTZyPk7yoNezI1WPoNZfVuOV/wqMwIhAJnBBMsMyfEsw05U
YNW+NcHg4ZTD01rGEJRp8cnPieDcMAoGCCqGSM49BAMDA2gAMGUCMQDyDd+IS7a1
Ai7E7nNdI6OQkswZX77SJyCuQaktNOVIBTEuJFPBMCDEH2AfDfDXL3MCMH0YQR6n
JIuubaqfjrpQ+/le8xQfTQoZpaw/+fRtiipWk3wGXGYesY/VeW5ZUh8Vzw==
-----END CERTIFICATE-----
```

```
{
  "mediaType": "application/vnd.dev.sigstore.bundle.v0.3+json",
  "verificationMaterial": {
    "certificate": {
      "rawBytes": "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"
    },
    "tlogEntries": [
      {
        "logIndex": "153346054",
        "logId": {
          "keyId": "wNI9atQGlz+VWfO6LRygH4QUfY/8W4RFwiT5i5WRgB0="
        },
        "kindVersion": {
          "kind": "hashedrekord",
          "version": "0.0.1"
        },
        "integratedTime": "1733325868",
        "inclusionPromise": {
          "signedEntryTimestamp": "MEYCIQDOkCkTfbIMjL1cOBY4P2kkjCtBXuzpb/XbEtcrabR/nAIhAOva/d/Bn2G1i5WGAS8w0gm/m1JR3pU2A3IswfPWLVze"
        },
        "inclusionProof": {
          "logIndex": "31441792",
          "rootHash": "sCkLtLIaW2OU5Sni+mp9gZQJFYgNz6/+z4nULFOW244=",
          "treeSize": "31441794",
          "hashes": [
            "VJNcWpltKQbCK5CZOKuyXDzDTZKXqEFuU7RgTf9IXiA=",
            "ME0n6scVBJQHn98yExc52ITvwDmqH18rsacIK4lYqy4=",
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
            "envelope": "rekor.sigstore.dev - 1193050959916656506\n31441794\nsCkLtLIaW2OU5Sni+mp9gZQJFYgNz6/+z4nULFOW244=\n\n— rekor.sigstore.dev wNI9ajBFAiEAtMuG8go1EjjAsh/yn0/hcWOwws27xm8BQxOnLqnPE8gCIBQpj3gqGNRCcqb3QPo4i1U8uvuEdgNde7tP4wxT9G1E\n"
          }
        },
        "canonicalizedBody": "eyJhcGlWZXJzaW9uIjoiMC4wLjEiLCJraW5kIjoiaGFzaGVkcmVrb3JkIiwic3BlYyI6eyJkYXRhIjp7Imhhc2giOnsiYWxnb3JpdGhtIjoic2hhMjU2IiwidmFsdWUiOiIzNmJiZTUwZWQ5Njg0MWQxMDQ0M2JjYjY3MGQ2NTU0ZjBhMzRiNzYxYmU2N2VjOWM0YThhZDJjMGM0NGNhNDJjIn19LCJzaWduYXR1cmUiOnsiY29udGVudCI6Ik1FVUNJRUFIOHZKdjZvbXFwaGtWTHRPNXVWeVMvb0l1RDBWaFFPeUxhbngxQm93Z0FpRUFxcXp1UUFaRXEreTFiS0w3SVRvME05cGtYZTE3Z29wdGtpOWZJa2NpYWlrPSIsInB1YmxpY0tleSI6eyJjb250ZW50IjoiTFMwdExTMUNSVWRKVGlCRFJWSlVTVVpKUTBGVVJTMHRMUzB0Q2sxSlNVaEdla05EUW5BeVowRjNTVUpCWjBsVlJEaFlSVGxKUkZnM1VtNXBPV3Q0Tm1aQmFuTmxSU3RhYzB4SmQwTm5XVWxMYjFwSmVtb3dSVUYzVFhjS1RucEZWazFDVFVkQk1WVkZRMmhOVFdNeWJHNWpNMUoyWTIxVmRWcEhWakpOVWpSM1NFRlpSRlpSVVVSRmVGWjZZVmRrZW1SSE9YbGFVekZ3WW01U2JBcGpiVEZzV2tkc2FHUkhWWGRJYUdOT1RXcFJlRTFxUVRCTlZGVjVUa1JKTkZkb1kwNU5hbEY0VFdwQk1FMVVWWHBPUkVrMFYycEJRVTFHYTNkRmQxbElDa3R2V2tsNmFqQkRRVkZaU1V0dldrbDZhakJFUVZGalJGRm5RVVY1TjNKR00yMXRNekJqVDJwTFVuUjNOazAzZDBSS1QyUlljMjFGVkcxaVlsSkVRV2tLYkhOSFlXMHpVR1pFYVRCbk1IbEhlRlZCYjFrME0wUmlSRTVzUVVRd1dYcFBVVUp4TjNscFJFNHdUakJqUmxaTGJ6WlBRMEppZDNkbloxYzBUVUUwUndwQk1WVmtSSGRGUWk5M1VVVkJkMGxJWjBSQlZFSm5UbFpJVTFWRlJFUkJTMEpuWjNKQ1owVkdRbEZqUkVGNlFXUkNaMDVXU0ZFMFJVWm5VVlY1TkVkUUNtMTJVbUpKU2s5VlptdDJVa3BzV1dWeWFqTXJNakkwZDBoM1dVUldVakJxUWtKbmQwWnZRVlV6T1ZCd2VqRlphMFZhWWpWeFRtcHdTMFpYYVhocE5Ga0tXa1E0ZDJOM1dVUldVakJTUVZGSUwwSkhhM2RhTkZwc1lVaFNNR05JVFRaTWVUbHVZVmhTYjJSWFNYVlpNamwwVEROT01GcFhXbWhpYlVwc1kyMWtiQXBqYVRrd1dsaE9NRXhZVG5Oak1rVjBXVmhTTUZwWVRqQlpXRkp3WWpJMGRreHRaSEJrUjJneFdXazVNMkl6U25KYWJYaDJaRE5OZG1OSVZtbGlSMng2Q21GRE5UVmlWM2hCWTIxV2JXTjVPVEJaVjJSNlRETlpkMHhxUVhWTlZGVjNUMUZaUzB0M1dVSkNRVWRFZG5wQlFrRlJVWEpoU0ZJd1kwaE5Oa3g1T1RBS1lqSjBiR0pwTldoWk0xSndZakkxZWt4dFpIQmtSMmd4V1c1V2VscFlTbXBpTWpVd1dsYzFNRXh0VG5aaVZFRlRRbWR2Y2tKblJVVkJXVTh2VFVGRlF3cENRVkozWkZoT2IwMUVXVWREYVhOSFFWRlJRbWMzT0hkQlVVMUZTMFJDYWs1SFZUQk5ha0UxV2tSQmVGbHRUVEZhYWxKcFdrUkJNMDVVVFhkT2VrcHRDazlFV1RGTlIwcHJUVEpWZVZwdFVYaFphbWQzUmxGWlMwdDNXVUpDUVVkRWRucEJRa0pCVVVoVlNGWnBZa2RzZW1GRVFYZENaMjl5UW1kRlJVRlpUeThLVFVGRlJrSkRTbnBrUjFadFdWYzFhVnBZU201YVdFbDJaRWRXZW1SRE1YcGlTRTVvVEZkR01HUkhWbnBrUjBZd1lWYzVkVTFDT0VkRGFYTkhRVkZSUWdwbk56aDNRVkZaUlVWWVNteGFiazEyWkVkR2JtTjVPVEpOUXpSM1RHcEZNVTFFYzBkRGFYTkhRVkZSUW1jM09IZEJVV2RGVEZGM2NtRklVakJqU0UwMkNreDVPVEJpTW5Sc1ltazFhRmt6VW5CaU1qVjZURzFrY0dSSGFERlpibFo2V2xoS2FtSXlOVEJhVnpVd1RHMU9kbUpVUWpGQ1oyOXlRbWRGUlVGWlR5OEtUVUZGU2tKSFkwMWFWMmd3WkVoQ2VrOXBPSFphTW13d1lVaFdhVXh0VG5aaVV6bDZaRWRXYlZsWE5XbGFXRXB1V2xoSmRtUkhWbnBrUXpGNllraE9hQXBNVjBZd1pFZFdlbVJIUmpCaFZ6bDFUSGsxYm1GWVVtOWtWMGwyWkRJNWVXRXlXbk5pTTJSNlRETkNNVmx0ZUhCak1tZDFaVmN4YzFGSVNteGFiazEyQ21SSFJtNWplVGt5VFVNMGQweHFSVEZOUkdkSFEybHpSMEZSVVVKbk56aDNRVkZ2UlV0bmQyOU5SMDB3V2xSUmVVMUViR3ROUkVacFdYcFdiVTVIU21zS1RVUmpNVTE2UVROTmJWazBUbXBWZDFsdFVYcGFWRXB0V2tSR2FVOUVRV1JDWjI5eVFtZEZSVUZaVHk5TlFVVk1Ra0U0VFVSWFpIQmtSMmd4V1dreGJ3cGlNMDR3V2xkUmQxSlJXVXRMZDFsQ1FrRkhSSFo2UVVKRVFWRXpSRVJXYjJSSVVuZGplbTkyVERKa2NHUkhhREZaYVRWcVlqSXdkbU16VW14YWJVWjFDbGx0Vm5sYU1sWjVURE5TYkdNelVYUmpNbmg2V1ZNeGFHUklVbXhqTTFKb1pFZHNkbUpxUVRSQ1oyOXlRbWRGUlVGWlR5OU5RVVZPUWtOdlRVdEVRbW9LVGtkVk1FMXFRVFZhUkVGNFdXMU5NVnBxVW1sYVJFRXpUbFJOZDA1NlNtMVBSRmt4VFVkS2EwMHlWWGxhYlZGNFdXcG5kMGxSV1V0TGQxbENRa0ZIUkFwMmVrRkNSR2RSVkVSQ1JubGFWMXA2VEROU2FGb3pUWFprYWtGMVRVTTBlRTVVUVZwQ1oyOXlRbWRGUlVGWlR5OU5RVVZRUWtGelRVTlVaelZOVkVVekNrMUVUWGhQVkVGMlFtZHZja0puUlVWQldVOHZUVUZGVVVKRFJVMUlNbWd3WkVoQ2VrOXBPSFphTW13d1lVaFdhVXh0VG5aaVV6bDZaRWRXYlZsWE5Xa0tXbGhLYmxwWVNYZEdkMWxMUzNkWlFrSkJSMFIyZWtGQ1JWRlJTa1JCWTNoUFJHTjZUWHBSTkUxSVZVZERhWE5IUVZGUlFtYzNPSGRCVWtsRlduZDRiQXBoU0ZJd1kwaE5Oa3g1T1c1aFdGSnZaRmRKZFZreU9YUk1NMDR3V2xkYWFHSnRTbXhqYldSc1kyazVNRnBZVGpCTVdFNXpZekpGZEZsWVVqQmFXRTR3Q2xsWVVuQmlNalIyVEcxa2NHUkhhREZaYVRrellqTktjbHB0ZUhaa00wMTJZMGhXYVdKSGJIcGhRelUxWWxkNFFXTnRWbTFqZVRrd1dWZGtla3d6V1hjS1RHcEJkVTFVVlhkUFFWbExTM2RaUWtKQlIwUjJla0ZDUlhkUmNVUkRaM2RaZWxKc1RrUkpkMDlYVVhkTlYwcHFUbGRaTUZsdFVYZE9lbFY2VFVSamVRcGFhbWN5VGxSQ2FWcEVUbXhOYlZwclRWZEpORTFDVVVkRGFYTkhRVkZSUW1jM09IZEJVbEZGUW1kM1JXTklWbnBoUkVKd1FtZHZja0puUlVWQldVOHZDazFCUlZaQ1JuTk5WMWRvTUdSSVFucFBhVGgyV2pKc01HRklWbWxNYlU1MllsTTVlbVJIVm0xWlZ6VnBXbGhLYmxwWVNYWmtSMVo2WkVNeGVtSklUbWdLVEZkR01HUkhWbnBrUjBZd1lWYzVkVXd5Um1wa1IyeDJZbTVOZG1OdVZuVmplVGg0VFdwRk1rMXFaekpOUkZFMVRXazVhR1JJVW14aVdFSXdZM2s0ZUFwTlFsbEhRMmx6UjBGUlVVSm5OemgzUVZKWlJVTkJkMGRqU0ZacFlrZHNhazFKUjB0Q1oyOXlRbWRGUlVGa1dqVkJaMUZEUWtoM1JXVm5RalJCU0ZsQkNqTlVNSGRoYzJKSVJWUktha2RTTkdOdFYyTXpRWEZLUzFoeWFtVlFTek12YURSd2VXZERPSEEzYnpSQlFVRkhWR3RyV0U5TlVVRkJRa0ZOUVZKNlFrWUtRV2xDYVZweVEyNTNZVUV5VFVwUGFrMXJWRnA1VUdzM2VXOU9aWHBKTVZkUWIwNWFabFoxVDFZdmQzRk5kMGxvUVVwdVFrSk5jMDE1WmtWemR6QTFWUXBaVGxjclRtTklaelJhVkVRd01YSkhSVXBTY0RoamJsQnBaVVJqVFVGdlIwTkRjVWRUVFRRNVFrRk5SRUV5WjBGTlIxVkRUVkZFZVVSa0swbFROMkV4Q2tGcE4wVTNiazVrU1RaUFVXdHpkMXBZTnpkVFNubERkVkZoYTNST1QxWkpRbFJGZFVwR1VFSk5RMFJGU0RKQlprUm1SRmhNTTAxRFRVZ3dXVkZTTm00S1NrbDFkV0poY1dacWNuQlJLeTlzWlRoNFVXWlVVVzlhY0dGM0x5dG1VblJwYVhCWGF6TjNSMWhIV1dWeldTOVdaVmMxV2xWb09GWjZkejA5Q2kwdExTMHRSVTVFSUVORlVsUkpSa2xEUVZSRkxTMHRMUzBLIn19fX0="
      }
    ]
  },
  "messageSignature": {
    "messageDigest": {
      "algorithm": "SHA2_256",
      "digest": "NrvlDtloQdEEQ7y2cNZVTwo0t2G+Z+ycSorSwMRMpCw="
    },
    "signature": "MEUCIEAH8vJv6omqphkVLtO5uVyS/oIuD0VhQOyLanx1BowgAiEAqqzuQAZEq+y1bKL7ITo0M9pkXe17goptki9fIkciaik="
  }
}
```
