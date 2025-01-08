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

