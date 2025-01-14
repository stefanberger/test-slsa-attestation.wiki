# slsa-github-generator

Source: [https://github.com/slsa-framework/slsa-github-generator/tree/main](https://github.com/slsa-framework/slsa-github-generator/tree/main)

"This repository contains free tools to generate and verify **SLSA Build Level 3** provenance for native GitHub projects using GitHub Actions."

## Verify:
```
$ ./slsa-verifier-linux-amd64 verify-artifact \
   --provenance-path ./multiple.intoto.jsonl \
   --source-uri github.com/stefanberger/test-slsa-attestation \
   output1
Verified signature against tlog entry index 153352180 at URL: https://rekor.sigstore.dev/api/v1/log/entries/108e9186e8c5677a28a091dad1d75e5d0dddeb13e625e63b6c45265304cd653b2e051509570b36e2
Verified build using builder "https://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0" at commit 4b02ee8aeea31551bcd7c98ed7f402d2a7260008
Verifying artifact output1: PASSED

PASSED: SLSA verification passed
```

## Details

The payload of multiple.intoto.jsonl contains a copy of the data provided by the [push webhook](https://docs.github.com/en/webhooks/webhook-events-and-payloads#push)

```
$ jq .payload < multiple.intoto.jsonl  | tr -d \" | base64 -d | jq
{
  "_type": "https://in-toto.io/Statement/v0.1",
  "predicateType": "https://slsa.dev/provenance/v0.2",
  "subject": [
    {
      "name": "output1",
      "digest": {
        "sha256": "5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5"
      }
    },
    {
      "name": "output2",
      "digest": {
        "sha256": "36bbe50ed96841d10443bcb670d6554f0a34b761be67ec9c4a8ad2c0c44ca42c"
      }
    }
  ],
  "predicate": {
    "builder": {
      "id": "https://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0"
    },
    "buildType": "https://github.com/slsa-framework/slsa-github-generator/generic@v1",
    "invocation": {
      "configSource": {
        "uri": "git+https://github.com/stefanberger/test-slsa-attestation@refs/tags/v0.0.20",
        "digest": {
          "sha1": "4b02ee8aeea31551bcd7c98ed7f402d2a7260008"
        },
        "entryPoint": ".github/workflows/publish.yml"
      },
      "parameters": {},
      "environment": {
        "github_actor": "stefanberger",
        "github_actor_id": "1873348",
        "github_base_ref": "",
        "github_event_name": "push",
        "github_event_payload": {
          "after": "38ccc73146dfa3de5edb9feffb4eb1b1a84a36cd",
          "base_ref": null,
          "before": "0000000000000000000000000000000000000000",
          "commits": [],
          "compare": "https://github.com/stefanberger/test-slsa-attestation/compare/v0.0.20",
          "created": true,
          "deleted": false,
          "forced": false,
          "head_commit": {
            "author": {
              "email": "stefanb@linux.ibm.com",
              "name": "Stefan Berger",
              "username": "stefanberger"
            },
            "committer": {
              "email": "stefanb@linux.ibm.com",
              "name": "Stefan Berger",
              "username": "stefanberger"
            },
            "distinct": true,
            "id": "4b02ee8aeea31551bcd7c98ed7f402d2a7260008",
            "message": "Use a key in an environment variable maintained by github to cosign",
            "timestamp": "2024-12-04T11:05:55-05:00",
            "tree_id": "e8c752df95d0b31a22ef3947ff0d805c1665a6a5",
            "url": "https://github.com/stefanberger/test-slsa-attestation/commit/4b02ee8aeea31551bcd7c98ed7f402d2a7260008"
          },
          "pusher": {
            "email": "stefanb@us.ibm.com",
            "name": "stefanberger"
          },
          "ref": "refs/tags/v0.0.20",
          "repository": {
            "allow_forking": true,
            "archive_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/{archive_format}{/ref}",
            "archived": false,
            "assignees_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/assignees{/user}",
            "blobs_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/git/blobs{/sha}",
            "branches_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/branches{/branch}",
            "clone_url": "https://github.com/stefanberger/test-slsa-attestation.git",
            "collaborators_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/collaborators{/collaborator}",
            "comments_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/comments{/number}",
            "commits_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/commits{/sha}",
            "compare_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/compare/{base}...{head}",
            "contents_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/contents/{+path}",
            "contributors_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/contributors",
            "created_at": 1732050873,
            "default_branch": "master",
            "deployments_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/deployments",
            "description": "Testing attestation and SLSA",
            "disabled": false,
            "downloads_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/downloads",
            "events_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/events",
            "fork": false,
            "forks": 0,
            "forks_count": 0,
            "forks_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/forks",
            "full_name": "stefanberger/test-slsa-attestation",
            "git_commits_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/git/commits{/sha}",
            "git_refs_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/git/refs{/sha}",
            "git_tags_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/git/tags{/sha}",
            "git_url": "git://github.com/stefanberger/test-slsa-attestation.git",
            "has_discussions": false,
            "has_downloads": true,
            "has_issues": true,
            "has_pages": false,
            "has_projects": true,
            "has_wiki": true,
            "homepage": null,
            "hooks_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/hooks",
            "html_url": "https://github.com/stefanberger/test-slsa-attestation",
            "id": 891170319,
            "is_template": false,
            "issue_comment_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/issues/comments{/number}",
            "issue_events_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/issues/events{/number}",
            "issues_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/issues{/number}",
            "keys_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/keys{/key_id}",
            "labels_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/labels{/name}",
            "language": null,
            "languages_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/languages",
            "license": null,
            "master_branch": "master",
            "merges_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/merges",
            "milestones_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/milestones{/number}",
            "mirror_url": null,
            "name": "test-slsa-attestation",
            "node_id": "R_kgDONR4uDw",
            "notifications_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/notifications{?since,all,participating}",
            "open_issues": 0,
            "open_issues_count": 0,
            "owner": {
              "avatar_url": "https://avatars.githubusercontent.com/u/1873348?v=4",
              "email": "stefanb@us.ibm.com",
              "events_url": "https://api.github.com/users/stefanberger/events{/privacy}",
              "followers_url": "https://api.github.com/users/stefanberger/followers",
              "following_url": "https://api.github.com/users/stefanberger/following{/other_user}",
              "gists_url": "https://api.github.com/users/stefanberger/gists{/gist_id}",
              "gravatar_id": "",
              "html_url": "https://github.com/stefanberger",
              "id": 1873348,
              "login": "stefanberger",
              "name": "stefanberger",
              "node_id": "MDQ6VXNlcjE4NzMzNDg=",
              "organizations_url": "https://api.github.com/users/stefanberger/orgs",
              "received_events_url": "https://api.github.com/users/stefanberger/received_events",
              "repos_url": "https://api.github.com/users/stefanberger/repos",
              "site_admin": false,
              "starred_url": "https://api.github.com/users/stefanberger/starred{/owner}{/repo}",
              "subscriptions_url": "https://api.github.com/users/stefanberger/subscriptions",
              "type": "User",
              "url": "https://api.github.com/users/stefanberger",
              "user_view_type": "public"
            },
            "private": false,
            "pulls_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/pulls{/number}",
            "pushed_at": 1733328376,
            "releases_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/releases{/id}",
            "size": 10,
            "ssh_url": "git@github.com:stefanberger/test-slsa-attestation.git",
            "stargazers": 0,
            "stargazers_count": 0,
            "stargazers_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/stargazers",
            "statuses_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/statuses/{sha}",
            "subscribers_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/subscribers",
            "subscription_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/subscription",
            "svn_url": "https://github.com/stefanberger/test-slsa-attestation",
            "tags_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/tags",
            "teams_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/teams",
            "topics": [],
            "trees_url": "https://api.github.com/repos/stefanberger/test-slsa-attestation/git/trees{/sha}",
            "updated_at": "2024-12-04T16:06:08Z",
            "url": "https://github.com/stefanberger/test-slsa-attestation",
            "visibility": "public",
            "watchers": 0,
            "watchers_count": 0,
            "web_commit_signoff_required": false
          },
          "sender": {
            "avatar_url": "https://avatars.githubusercontent.com/u/1873348?v=4",
            "events_url": "https://api.github.com/users/stefanberger/events{/privacy}",
            "followers_url": "https://api.github.com/users/stefanberger/followers",
            "following_url": "https://api.github.com/users/stefanberger/following{/other_user}",
            "gists_url": "https://api.github.com/users/stefanberger/gists{/gist_id}",
            "gravatar_id": "",
            "html_url": "https://github.com/stefanberger",
            "id": 1873348,
            "login": "stefanberger",
            "node_id": "MDQ6VXNlcjE4NzMzNDg=",
            "organizations_url": "https://api.github.com/users/stefanberger/orgs",
            "received_events_url": "https://api.github.com/users/stefanberger/received_events",
            "repos_url": "https://api.github.com/users/stefanberger/repos",
            "site_admin": false,
            "starred_url": "https://api.github.com/users/stefanberger/starred{/owner}{/repo}",
            "subscriptions_url": "https://api.github.com/users/stefanberger/subscriptions",
            "type": "User",
            "url": "https://api.github.com/users/stefanberger",
            "user_view_type": "public"
          }
        },
        "github_head_ref": "",
        "github_ref": "refs/tags/v0.0.20",
        "github_ref_type": "tag",
        "github_repository_id": "891170319",
        "github_repository_owner": "stefanberger",
        "github_repository_owner_id": "1873348",
        "github_run_attempt": "1",
        "github_run_id": "12163686370",
        "github_run_number": "22",
        "github_sha1": "4b02ee8aeea31551bcd7c98ed7f402d2a7260008"
      }
    },
    "metadata": {
      "buildInvocationID": "12163686370-1",
      "completeness": {
        "parameters": true,
        "environment": false,
        "materials": false
      },
      "reproducible": false
    },
    "materials": [
      {
        "uri": "git+https://github.com/stefanberger/test-slsa-attestation@refs/tags/v0.0.20",
        "digest": {
          "sha1": "4b02ee8aeea31551bcd7c98ed7f402d2a7260008"
        }
      }
    ]
  }
}
```

```
$ echo -en $(jq .signatures[0].cert < multiple.intoto.jsonl  | tr -d "\"") | openssl x509 -inform pem -text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            61:20:d2:b5:30:07:43:f9:79:d7:37:c9:17:1e:d4:fd:9e:99:1a:83
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: O=sigstore.dev, CN=sigstore-intermediate
        Validity
            Not Before: Dec  4 16:07:41 2024 GMT
            Not After : Dec  4 16:17:41 2024 GMT
        Subject:
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:7c:99:fd:8c:11:d1:65:2e:84:10:b3:1c:e3:e0:
                    56:63:24:e3:23:da:5f:40:57:a6:17:d2:fa:f4:e1:
                    88:eb:03:8f:f7:63:e8:d6:3d:36:38:23:2a:5a:1d:
                    10:1c:cf:d4:09:82:31:72:b1:41:87:d9:0b:78:0c:
                    97:b1:7f:5a:7a
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                Code Signing
            X509v3 Subject Key Identifier:
                0A:C9:40:06:76:23:CA:CF:94:5D:CF:44:C1:B0:0F:A2:D7:B7:B0:55
            X509v3 Authority Key Identifier:
                DF:D3:E9:CF:56:24:11:96:F9:A8:D8:E9:28:55:A2:C6:2E:18:64:3F
            X509v3 Subject Alternative Name: critical
                URI:https://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0
            1.3.6.1.4.1.57264.1.1:
                https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.2:
                push
            1.3.6.1.4.1.57264.1.3:
                4b02ee8aeea31551bcd7c98ed7f402d2a7260008
            1.3.6.1.4.1.57264.1.4:
                Publish
            1.3.6.1.4.1.57264.1.5:
                stefanberger/test-slsa-attestation
            1.3.6.1.4.1.57264.1.6:
                refs/tags/v0.0.20
            1.3.6.1.4.1.57264.1.8:
                .+https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.9:
                .vhttps://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0
            1.3.6.1.4.1.57264.1.10:
                .(5a775b367a56d5bd118a224a811bba288150a563
            1.3.6.1.4.1.57264.1.11:
github-hosted   .
            1.3.6.1.4.1.57264.1.12:
                .5https://github.com/stefanberger/test-slsa-attestation
            1.3.6.1.4.1.57264.1.13:
                .(4b02ee8aeea31551bcd7c98ed7f402d2a7260008
            1.3.6.1.4.1.57264.1.14:
                ..refs/tags/v0.0.20
            1.3.6.1.4.1.57264.1.15:
                ..891170319
            1.3.6.1.4.1.57264.1.16:
                ..https://github.com/stefanberger
            1.3.6.1.4.1.57264.1.17:
                ..1873348
            1.3.6.1.4.1.57264.1.18:
                .ehttps://github.com/stefanberger/test-slsa-attestation/.github/workflows/publish.yml@refs/tags/v0.0.20
            1.3.6.1.4.1.57264.1.19:
                .(4b02ee8aeea31551bcd7c98ed7f402d2a7260008
            1.3.6.1.4.1.57264.1.20:
                ..push
            1.3.6.1.4.1.57264.1.21:
                .Yhttps://github.com/stefanberger/test-slsa-attestation/actions/runs/12163686370/attempts/1
            1.3.6.1.4.1.57264.1.22:
                ..public
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : DD:3D:30:6A:C6:C7:11:32:63:19:1E:1C:99:67:37:02:
                                A2:4A:5E:B8:DE:3C:AD:FF:87:8A:72:80:2F:29:EE:8E
                    Timestamp : Dec  4 16:07:41.981 2024 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:11:F3:8A:19:F1:B7:4B:B7:FE:6E:DC:64:
                                CA:60:29:26:F7:A1:AA:16:F5:D9:3D:3C:19:71:FF:FF:
                                63:7C:FE:9C:02:21:00:87:EB:F8:69:4B:8C:0E:13:DF:
                                1E:40:93:2B:2F:53:C2:39:05:C8:4B:94:58:F8:85:9B:
                                DD:1F:7D:64:1E:36:E9
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:66:02:31:00:ac:d2:ba:2a:00:ff:d1:4d:a5:63:65:3a:bf:
        b2:3d:0e:6a:df:85:ee:71:2a:9c:7f:3f:8f:86:fd:54:68:d5:
        8e:69:86:ad:b8:ec:6c:6e:bf:20:41:cb:94:a9:fe:47:ef:02:
        31:00:c3:34:66:62:c5:24:47:67:8d:ba:b5:ac:a8:48:90:66:
        8b:2d:0e:fb:4e:c8:c7:98:9a:c0:db:0b:4a:4f:90:f6:b7:69:
        d8:4f:52:2a:a8:36:a9:00:0f:99:52:1a:74:ec
-----BEGIN CERTIFICATE-----
MIIHPDCCBsGgAwIBAgIUYSDStTAHQ/l51zfJFx7U/Z6ZGoMwCgYIKoZIzj0EAwMw
NzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRl
cm1lZGlhdGUwHhcNMjQxMjA0MTYwNzQxWhcNMjQxMjA0MTYxNzQxWjAAMFkwEwYH
KoZIzj0CAQYIKoZIzj0DAQcDQgAEfJn9jBHRZS6EELMc4+BWYyTjI9pfQFemF9L6
9OGI6wOP92Po1j02OCMqWh0QHM/UCYIxcrFBh9kLeAyXsX9aeqOCBeAwggXcMA4G
A1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAdBgNVHQ4EFgQUCslA
BnYjys+UXc9EwbAPote3sFUwHwYDVR0jBBgwFoAU39Ppz1YkEZb5qNjpKFWixi4Y
ZD8wgYQGA1UdEQEB/wR6MHiGdmh0dHBzOi8vZ2l0aHViLmNvbS9zbHNhLWZyYW1l
d29yay9zbHNhLWdpdGh1Yi1nZW5lcmF0b3IvLmdpdGh1Yi93b3JrZmxvd3MvZ2Vu
ZXJhdG9yX2dlbmVyaWNfc2xzYTMueW1sQHJlZnMvdGFncy92Mi4wLjAwOQYKKwYB
BAGDvzABAQQraHR0cHM6Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50
LmNvbTASBgorBgEEAYO/MAECBARwdXNoMDYGCisGAQQBg78wAQMEKDRiMDJlZThh
ZWVhMzE1NTFiY2Q3Yzk4ZWQ3ZjQwMmQyYTcyNjAwMDgwFQYKKwYBBAGDvzABBAQH
UHVibGlzaDAwBgorBgEEAYO/MAEFBCJzdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0
dGVzdGF0aW9uMB8GCisGAQQBg78wAQYEEXJlZnMvdGFncy92MC4wLjIwMDsGCisG
AQQBg78wAQgELQwraHR0cHM6Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250
ZW50LmNvbTCBhgYKKwYBBAGDvzABCQR4DHZodHRwczovL2dpdGh1Yi5jb20vc2xz
YS1mcmFtZXdvcmsvc2xzYS1naXRodWItZ2VuZXJhdG9yLy5naXRodWIvd29ya2Zs
b3dzL2dlbmVyYXRvcl9nZW5lcmljX3Nsc2EzLnltbEByZWZzL3RhZ3MvdjIuMC4w
MDgGCisGAQQBg78wAQoEKgwoNWE3NzViMzY3YTU2ZDViZDExOGEyMjRhODExYmJh
Mjg4MTUwYTU2MzAdBgorBgEEAYO/MAELBA8MDWdpdGh1Yi1ob3N0ZWQwRQYKKwYB
BAGDvzABDAQ3DDVodHRwczovL2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3Qt
c2xzYS1hdHRlc3RhdGlvbjA4BgorBgEEAYO/MAENBCoMKDRiMDJlZThhZWVhMzE1
NTFiY2Q3Yzk4ZWQ3ZjQwMmQyYTcyNjAwMDgwIQYKKwYBBAGDvzABDgQTDBFyZWZz
L3RhZ3MvdjAuMC4yMDAZBgorBgEEAYO/MAEPBAsMCTg5MTE3MDMxOTAvBgorBgEE
AYO/MAEQBCEMH2h0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIwFwYKKwYB
BAGDvzABEQQJDAcxODczMzQ4MHUGCisGAQQBg78wARIEZwxlaHR0cHM6Ly9naXRo
dWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vLmdpdGh1
Yi93b3JrZmxvd3MvcHVibGlzaC55bWxAcmVmcy90YWdzL3YwLjAuMjAwOAYKKwYB
BAGDvzABEwQqDCg0YjAyZWU4YWVlYTMxNTUxYmNkN2M5OGVkN2Y0MDJkMmE3MjYw
MDA4MBQGCisGAQQBg78wARQEBgwEcHVzaDBpBgorBgEEAYO/MAEVBFsMWWh0dHBz
Oi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9u
L2FjdGlvbnMvcnVucy8xMjE2MzY4NjM3MC9hdHRlbXB0cy8xMBYGCisGAQQBg78w
ARYECAwGcHVibGljMIGKBgorBgEEAdZ5AgQCBHwEegB4AHYA3T0wasbHETJjGR4c
mWc3AqJKXrjePK3/h4pygC8p7o4AAAGTkm1gnQAABAMARzBFAiAR84oZ8bdLt/5u
3GTKYCkm96GqFvXZPTwZcf//Y3z+nAIhAIfr+GlLjA4T3x5AkysvU8I5BchLlFj4
hZvdH31kHjbpMAoGCCqGSM49BAMDA2kAMGYCMQCs0roqAP/RTaVjZTq/sj0Oat+F
7nEqnH8/j4b9VGjVjmmGrbjsbG6/IEHLlKn+R+8CMQDDNGZixSRHZ426tayoSJBm
iy0O+07Ix5iawNsLSk+Q9rdp2E9SKqg2qQAPmVIadOw=
-----END CERTIFICATE-----
```

```
$ jq < multiple.intoto.jsonl
{
  "payloadType": "application/vnd.in-toto+json",
  "payload": "eyJfdHlwZSI6Imh0dHBzOi8vaW4tdG90by5pby9TdGF0ZW1lbnQvdjAuMSIsInByZWRpY2F0ZVR5cGUiOiJodHRwczovL3Nsc2EuZGV2L3Byb3ZlbmFuY2UvdjAuMiIsInN1YmplY3QiOlt7Im5hbWUiOiJvdXRwdXQxIiwiZGlnZXN0Ijp7InNoYTI1NiI6IjU5OTQ0NzFhYmIwMTExMmFmY2MxODE1OWY2Y2M3NGI0ZjUxMWI5OTgwNmRhNTliM2NhZjVhOWMxNzNjYWNmYzUifX0seyJuYW1lIjoib3V0cHV0MiIsImRpZ2VzdCI6eyJzaGEyNTYiOiIzNmJiZTUwZWQ5Njg0MWQxMDQ0M2JjYjY3MGQ2NTU0ZjBhMzRiNzYxYmU2N2VjOWM0YThhZDJjMGM0NGNhNDJjIn19XSwicHJlZGljYXRlIjp7ImJ1aWxkZXIiOnsiaWQiOiJodHRwczovL2dpdGh1Yi5jb20vc2xzYS1mcmFtZXdvcmsvc2xzYS1naXRodWItZ2VuZXJhdG9yLy5naXRodWIvd29ya2Zsb3dzL2dlbmVyYXRvcl9nZW5lcmljX3Nsc2EzLnltbEByZWZzL3RhZ3MvdjIuMC4wIn0sImJ1aWxkVHlwZSI6Imh0dHBzOi8vZ2l0aHViLmNvbS9zbHNhLWZyYW1ld29yay9zbHNhLWdpdGh1Yi1nZW5lcmF0b3IvZ2VuZXJpY0B2MSIsImludm9jYXRpb24iOnsiY29uZmlnU291cmNlIjp7InVyaSI6ImdpdCtodHRwczovL2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbkByZWZzL3RhZ3MvdjAuMC4yMCIsImRpZ2VzdCI6eyJzaGExIjoiNGIwMmVlOGFlZWEzMTU1MWJjZDdjOThlZDdmNDAyZDJhNzI2MDAwOCJ9LCJlbnRyeVBvaW50IjoiLmdpdGh1Yi93b3JrZmxvd3MvcHVibGlzaC55bWwifSwicGFyYW1ldGVycyI6e30sImVudmlyb25tZW50Ijp7ImdpdGh1Yl9hY3RvciI6InN0ZWZhbmJlcmdlciIsImdpdGh1Yl9hY3Rvcl9pZCI6IjE4NzMzNDgiLCJnaXRodWJfYmFzZV9yZWYiOiIiLCJnaXRodWJfZXZlbnRfbmFtZSI6InB1c2giLCJnaXRodWJfZXZlbnRfcGF5bG9hZCI6eyJhZnRlciI6IjM4Y2NjNzMxNDZkZmEzZGU1ZWRiOWZlZmZiNGViMWIxYTg0YTM2Y2QiLCJiYXNlX3JlZiI6bnVsbCwiYmVmb3JlIjoiMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMCIsImNvbW1pdHMiOltdLCJjb21wYXJlIjoiaHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vY29tcGFyZS92MC4wLjIwIiwiY3JlYXRlZCI6dHJ1ZSwiZGVsZXRlZCI6ZmFsc2UsImZvcmNlZCI6ZmFsc2UsImhlYWRfY29tbWl0Ijp7ImF1dGhvciI6eyJlbWFpbCI6InN0ZWZhbmJAbGludXguaWJtLmNvbSIsIm5hbWUiOiJTdGVmYW4gQmVyZ2VyIiwidXNlcm5hbWUiOiJzdGVmYW5iZXJnZXIifSwiY29tbWl0dGVyIjp7ImVtYWlsIjoic3RlZmFuYkBsaW51eC5pYm0uY29tIiwibmFtZSI6IlN0ZWZhbiBCZXJnZXIiLCJ1c2VybmFtZSI6InN0ZWZhbmJlcmdlciJ9LCJkaXN0aW5jdCI6dHJ1ZSwiaWQiOiI0YjAyZWU4YWVlYTMxNTUxYmNkN2M5OGVkN2Y0MDJkMmE3MjYwMDA4IiwibWVzc2FnZSI6IlVzZSBhIGtleSBpbiBhbiBlbnZpcm9ubWVudCB2YXJpYWJsZSBtYWludGFpbmVkIGJ5IGdpdGh1YiB0byBjb3NpZ24iLCJ0aW1lc3RhbXAiOiIyMDI0LTEyLTA0VDExOjA1OjU1LTA1OjAwIiwidHJlZV9pZCI6ImU4Yzc1MmRmOTVkMGIzMWEyMmVmMzk0N2ZmMGQ4MDVjMTY2NWE2YTUiLCJ1cmwiOiJodHRwczovL2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9jb21taXQvNGIwMmVlOGFlZWEzMTU1MWJjZDdjOThlZDdmNDAyZDJhNzI2MDAwOCJ9LCJwdXNoZXIiOnsiZW1haWwiOiJzdGVmYW5iQHVzLmlibS5jb20iLCJuYW1lIjoic3RlZmFuYmVyZ2VyIn0sInJlZiI6InJlZnMvdGFncy92MC4wLjIwIiwicmVwb3NpdG9yeSI6eyJhbGxvd19mb3JraW5nIjp0cnVlLCJhcmNoaXZlX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi97YXJjaGl2ZV9mb3JtYXR9ey9yZWZ9IiwiYXJjaGl2ZWQiOmZhbHNlLCJhc3NpZ25lZXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2Fzc2lnbmVlc3svdXNlcn0iLCJibG9ic191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vZ2l0L2Jsb2Jzey9zaGF9IiwiYnJhbmNoZXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2JyYW5jaGVzey9icmFuY2h9IiwiY2xvbmVfdXJsIjoiaHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24uZ2l0IiwiY29sbGFib3JhdG9yc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vY29sbGFib3JhdG9yc3svY29sbGFib3JhdG9yfSIsImNvbW1lbnRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9jb21tZW50c3svbnVtYmVyfSIsImNvbW1pdHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2NvbW1pdHN7L3NoYX0iLCJjb21wYXJlX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9jb21wYXJlL3tiYXNlfS4uLntoZWFkfSIsImNvbnRlbnRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9jb250ZW50cy97K3BhdGh9IiwiY29udHJpYnV0b3JzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9jb250cmlidXRvcnMiLCJjcmVhdGVkX2F0IjoxNzMyMDUwODczLCJkZWZhdWx0X2JyYW5jaCI6Im1hc3RlciIsImRlcGxveW1lbnRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9kZXBsb3ltZW50cyIsImRlc2NyaXB0aW9uIjoiVGVzdGluZyBhdHRlc3RhdGlvbiBhbmQgU0xTQSIsImRpc2FibGVkIjpmYWxzZSwiZG93bmxvYWRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9kb3dubG9hZHMiLCJldmVudHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2V2ZW50cyIsImZvcmsiOmZhbHNlLCJmb3JrcyI6MCwiZm9ya3NfY291bnQiOjAsImZvcmtzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9mb3JrcyIsImZ1bGxfbmFtZSI6InN0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24iLCJnaXRfY29tbWl0c191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vZ2l0L2NvbW1pdHN7L3NoYX0iLCJnaXRfcmVmc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vZ2l0L3JlZnN7L3NoYX0iLCJnaXRfdGFnc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vZ2l0L3RhZ3N7L3NoYX0iLCJnaXRfdXJsIjoiZ2l0Oi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uLmdpdCIsImhhc19kaXNjdXNzaW9ucyI6ZmFsc2UsImhhc19kb3dubG9hZHMiOnRydWUsImhhc19pc3N1ZXMiOnRydWUsImhhc19wYWdlcyI6ZmFsc2UsImhhc19wcm9qZWN0cyI6dHJ1ZSwiaGFzX3dpa2kiOnRydWUsImhvbWVwYWdlIjpudWxsLCJob29rc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vaG9va3MiLCJodG1sX3VybCI6Imh0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uIiwiaWQiOjg5MTE3MDMxOSwiaXNfdGVtcGxhdGUiOmZhbHNlLCJpc3N1ZV9jb21tZW50X3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9pc3N1ZXMvY29tbWVudHN7L251bWJlcn0iLCJpc3N1ZV9ldmVudHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2lzc3Vlcy9ldmVudHN7L251bWJlcn0iLCJpc3N1ZXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2lzc3Vlc3svbnVtYmVyfSIsImtleXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2tleXN7L2tleV9pZH0iLCJsYWJlbHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2xhYmVsc3svbmFtZX0iLCJsYW5ndWFnZSI6bnVsbCwibGFuZ3VhZ2VzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9sYW5ndWFnZXMiLCJsaWNlbnNlIjpudWxsLCJtYXN0ZXJfYnJhbmNoIjoibWFzdGVyIiwibWVyZ2VzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9tZXJnZXMiLCJtaWxlc3RvbmVzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9taWxlc3RvbmVzey9udW1iZXJ9IiwibWlycm9yX3VybCI6bnVsbCwibmFtZSI6InRlc3Qtc2xzYS1hdHRlc3RhdGlvbiIsIm5vZGVfaWQiOiJSX2tnRE9OUjR1RHciLCJub3RpZmljYXRpb25zX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9ub3RpZmljYXRpb25zez9zaW5jZSxhbGwscGFydGljaXBhdGluZ30iLCJvcGVuX2lzc3VlcyI6MCwib3Blbl9pc3N1ZXNfY291bnQiOjAsIm93bmVyIjp7ImF2YXRhcl91cmwiOiJodHRwczovL2F2YXRhcnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tL3UvMTg3MzM0OD92PTQiLCJlbWFpbCI6InN0ZWZhbmJAdXMuaWJtLmNvbSIsImV2ZW50c191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9ldmVudHN7L3ByaXZhY3l9IiwiZm9sbG93ZXJzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL2ZvbGxvd2VycyIsImZvbGxvd2luZ191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9mb2xsb3dpbmd7L290aGVyX3VzZXJ9IiwiZ2lzdHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIvZ2lzdHN7L2dpc3RfaWR9IiwiZ3JhdmF0YXJfaWQiOiIiLCJodG1sX3VybCI6Imh0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIiLCJpZCI6MTg3MzM0OCwibG9naW4iOiJzdGVmYW5iZXJnZXIiLCJuYW1lIjoic3RlZmFuYmVyZ2VyIiwibm9kZV9pZCI6Ik1EUTZWWE5sY2pFNE56TXpORGc9Iiwib3JnYW5pemF0aW9uc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9vcmdzIiwicmVjZWl2ZWRfZXZlbnRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL3JlY2VpdmVkX2V2ZW50cyIsInJlcG9zX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL3JlcG9zIiwic2l0ZV9hZG1pbiI6ZmFsc2UsInN0YXJyZWRfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIvc3RhcnJlZHsvb3duZXJ9ey9yZXBvfSIsInN1YnNjcmlwdGlvbnNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIvc3Vic2NyaXB0aW9ucyIsInR5cGUiOiJVc2VyIiwidXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIiLCJ1c2VyX3ZpZXdfdHlwZSI6InB1YmxpYyJ9LCJwcml2YXRlIjpmYWxzZSwicHVsbHNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL3B1bGxzey9udW1iZXJ9IiwicHVzaGVkX2F0IjoxNzMzMzI4Mzc2LCJyZWxlYXNlc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3JlcG9zL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vcmVsZWFzZXN7L2lkfSIsInNpemUiOjEwLCJzc2hfdXJsIjoiZ2l0QGdpdGh1Yi5jb206c3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi5naXQiLCJzdGFyZ2F6ZXJzIjowLCJzdGFyZ2F6ZXJzX2NvdW50IjowLCJzdGFyZ2F6ZXJzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9zdGFyZ2F6ZXJzIiwic3RhdHVzZXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL3N0YXR1c2VzL3tzaGF9Iiwic3Vic2NyaWJlcnNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL3N1YnNjcmliZXJzIiwic3Vic2NyaXB0aW9uX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi9zdWJzY3JpcHRpb24iLCJzdm5fdXJsIjoiaHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24iLCJ0YWdzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vcmVwb3Mvc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbi90YWdzIiwidGVhbXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL3RlYW1zIiwidG9waWNzIjpbXSwidHJlZXNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS9yZXBvcy9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uL2dpdC90cmVlc3svc2hhfSIsInVwZGF0ZWRfYXQiOiIyMDI0LTEyLTA0VDE2OjA2OjA4WiIsInVybCI6Imh0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9uIiwidmlzaWJpbGl0eSI6InB1YmxpYyIsIndhdGNoZXJzIjowLCJ3YXRjaGVyc19jb3VudCI6MCwid2ViX2NvbW1pdF9zaWdub2ZmX3JlcXVpcmVkIjpmYWxzZX0sInNlbmRlciI6eyJhdmF0YXJfdXJsIjoiaHR0cHM6Ly9hdmF0YXJzLmdpdGh1YnVzZXJjb250ZW50LmNvbS91LzE4NzMzNDg/dj00IiwiZXZlbnRzX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL2V2ZW50c3svcHJpdmFjeX0iLCJmb2xsb3dlcnNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIvZm9sbG93ZXJzIiwiZm9sbG93aW5nX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL2ZvbGxvd2luZ3svb3RoZXJfdXNlcn0iLCJnaXN0c191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9naXN0c3svZ2lzdF9pZH0iLCJncmF2YXRhcl9pZCI6IiIsImh0bWxfdXJsIjoiaHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlciIsImlkIjoxODczMzQ4LCJsb2dpbiI6InN0ZWZhbmJlcmdlciIsIm5vZGVfaWQiOiJNRFE2VlhObGNqRTROek16TkRnPSIsIm9yZ2FuaXphdGlvbnNfdXJsIjoiaHR0cHM6Ly9hcGkuZ2l0aHViLmNvbS91c2Vycy9zdGVmYW5iZXJnZXIvb3JncyIsInJlY2VpdmVkX2V2ZW50c191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9yZWNlaXZlZF9ldmVudHMiLCJyZXBvc191cmwiOiJodHRwczovL2FwaS5naXRodWIuY29tL3VzZXJzL3N0ZWZhbmJlcmdlci9yZXBvcyIsInNpdGVfYWRtaW4iOmZhbHNlLCJzdGFycmVkX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL3N0YXJyZWR7L293bmVyfXsvcmVwb30iLCJzdWJzY3JpcHRpb25zX3VybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyL3N1YnNjcmlwdGlvbnMiLCJ0eXBlIjoiVXNlciIsInVybCI6Imh0dHBzOi8vYXBpLmdpdGh1Yi5jb20vdXNlcnMvc3RlZmFuYmVyZ2VyIiwidXNlcl92aWV3X3R5cGUiOiJwdWJsaWMifX0sImdpdGh1Yl9oZWFkX3JlZiI6IiIsImdpdGh1Yl9yZWYiOiJyZWZzL3RhZ3MvdjAuMC4yMCIsImdpdGh1Yl9yZWZfdHlwZSI6InRhZyIsImdpdGh1Yl9yZXBvc2l0b3J5X2lkIjoiODkxMTcwMzE5IiwiZ2l0aHViX3JlcG9zaXRvcnlfb3duZXIiOiJzdGVmYW5iZXJnZXIiLCJnaXRodWJfcmVwb3NpdG9yeV9vd25lcl9pZCI6IjE4NzMzNDgiLCJnaXRodWJfcnVuX2F0dGVtcHQiOiIxIiwiZ2l0aHViX3J1bl9pZCI6IjEyMTYzNjg2MzcwIiwiZ2l0aHViX3J1bl9udW1iZXIiOiIyMiIsImdpdGh1Yl9zaGExIjoiNGIwMmVlOGFlZWEzMTU1MWJjZDdjOThlZDdmNDAyZDJhNzI2MDAwOCJ9fSwibWV0YWRhdGEiOnsiYnVpbGRJbnZvY2F0aW9uSUQiOiIxMjE2MzY4NjM3MC0xIiwiY29tcGxldGVuZXNzIjp7InBhcmFtZXRlcnMiOnRydWUsImVudmlyb25tZW50IjpmYWxzZSwibWF0ZXJpYWxzIjpmYWxzZX0sInJlcHJvZHVjaWJsZSI6ZmFsc2V9LCJtYXRlcmlhbHMiOlt7InVyaSI6ImdpdCtodHRwczovL2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3Qtc2xzYS1hdHRlc3RhdGlvbkByZWZzL3RhZ3MvdjAuMC4yMCIsImRpZ2VzdCI6eyJzaGExIjoiNGIwMmVlOGFlZWEzMTU1MWJjZDdjOThlZDdmNDAyZDJhNzI2MDAwOCJ9fV19fQ==",
  "signatures": [
    {
      "keyid": "",
      "sig": "MEUCIFfTDS1RPwuO0c1I+4jY0MVXgQEfRuJ/eAqtDLjbCoqMAiEAuwX+h459Txq1hvDv3FsBPHjq21LeESY7rv1FXtJS+LM=",
      "cert": "-----BEGIN CERTIFICATE-----\nMIIHPDCCBsGgAwIBAgIUYSDStTAHQ/l51zfJFx7U/Z6ZGoMwCgYIKoZIzj0EAwMw\nNzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRl\ncm1lZGlhdGUwHhcNMjQxMjA0MTYwNzQxWhcNMjQxMjA0MTYxNzQxWjAAMFkwEwYH\nKoZIzj0CAQYIKoZIzj0DAQcDQgAEfJn9jBHRZS6EELMc4+BWYyTjI9pfQFemF9L6\n9OGI6wOP92Po1j02OCMqWh0QHM/UCYIxcrFBh9kLeAyXsX9aeqOCBeAwggXcMA4G\nA1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAdBgNVHQ4EFgQUCslA\nBnYjys+UXc9EwbAPote3sFUwHwYDVR0jBBgwFoAU39Ppz1YkEZb5qNjpKFWixi4Y\nZD8wgYQGA1UdEQEB/wR6MHiGdmh0dHBzOi8vZ2l0aHViLmNvbS9zbHNhLWZyYW1l\nd29yay9zbHNhLWdpdGh1Yi1nZW5lcmF0b3IvLmdpdGh1Yi93b3JrZmxvd3MvZ2Vu\nZXJhdG9yX2dlbmVyaWNfc2xzYTMueW1sQHJlZnMvdGFncy92Mi4wLjAwOQYKKwYB\nBAGDvzABAQQraHR0cHM6Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50\nLmNvbTASBgorBgEEAYO/MAECBARwdXNoMDYGCisGAQQBg78wAQMEKDRiMDJlZThh\nZWVhMzE1NTFiY2Q3Yzk4ZWQ3ZjQwMmQyYTcyNjAwMDgwFQYKKwYBBAGDvzABBAQH\nUHVibGlzaDAwBgorBgEEAYO/MAEFBCJzdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0\ndGVzdGF0aW9uMB8GCisGAQQBg78wAQYEEXJlZnMvdGFncy92MC4wLjIwMDsGCisG\nAQQBg78wAQgELQwraHR0cHM6Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250\nZW50LmNvbTCBhgYKKwYBBAGDvzABCQR4DHZodHRwczovL2dpdGh1Yi5jb20vc2xz\nYS1mcmFtZXdvcmsvc2xzYS1naXRodWItZ2VuZXJhdG9yLy5naXRodWIvd29ya2Zs\nb3dzL2dlbmVyYXRvcl9nZW5lcmljX3Nsc2EzLnltbEByZWZzL3RhZ3MvdjIuMC4w\nMDgGCisGAQQBg78wAQoEKgwoNWE3NzViMzY3YTU2ZDViZDExOGEyMjRhODExYmJh\nMjg4MTUwYTU2MzAdBgorBgEEAYO/MAELBA8MDWdpdGh1Yi1ob3N0ZWQwRQYKKwYB\nBAGDvzABDAQ3DDVodHRwczovL2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3Qt\nc2xzYS1hdHRlc3RhdGlvbjA4BgorBgEEAYO/MAENBCoMKDRiMDJlZThhZWVhMzE1\nNTFiY2Q3Yzk4ZWQ3ZjQwMmQyYTcyNjAwMDgwIQYKKwYBBAGDvzABDgQTDBFyZWZz\nL3RhZ3MvdjAuMC4yMDAZBgorBgEEAYO/MAEPBAsMCTg5MTE3MDMxOTAvBgorBgEE\nAYO/MAEQBCEMH2h0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIwFwYKKwYB\nBAGDvzABEQQJDAcxODczMzQ4MHUGCisGAQQBg78wARIEZwxlaHR0cHM6Ly9naXRo\ndWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0LXNsc2EtYXR0ZXN0YXRpb24vLmdpdGh1\nYi93b3JrZmxvd3MvcHVibGlzaC55bWxAcmVmcy90YWdzL3YwLjAuMjAwOAYKKwYB\nBAGDvzABEwQqDCg0YjAyZWU4YWVlYTMxNTUxYmNkN2M5OGVkN2Y0MDJkMmE3MjYw\nMDA4MBQGCisGAQQBg78wARQEBgwEcHVzaDBpBgorBgEEAYO/MAEVBFsMWWh0dHBz\nOi8vZ2l0aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC1zbHNhLWF0dGVzdGF0aW9u\nL2FjdGlvbnMvcnVucy8xMjE2MzY4NjM3MC9hdHRlbXB0cy8xMBYGCisGAQQBg78w\nARYECAwGcHVibGljMIGKBgorBgEEAdZ5AgQCBHwEegB4AHYA3T0wasbHETJjGR4c\nmWc3AqJKXrjePK3/h4pygC8p7o4AAAGTkm1gnQAABAMARzBFAiAR84oZ8bdLt/5u\n3GTKYCkm96GqFvXZPTwZcf//Y3z+nAIhAIfr+GlLjA4T3x5AkysvU8I5BchLlFj4\nhZvdH31kHjbpMAoGCCqGSM49BAMDA2kAMGYCMQCs0roqAP/RTaVjZTq/sj0Oat+F\n7nEqnH8/j4b9VGjVjmmGrbjsbG6/IEHLlKn+R+8CMQDDNGZixSRHZ426tayoSJBm\niy0O+07Ix5iawNsLSk+Q9rdp2E9SKqg2qQAPmVIadOw=\n-----END CERTIFICATE-----\n"
    }
  ]
}

```