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
        "uri": "git+https://github.com/stefanberger/test@refs/tags/v0.0.1",
        "digest": {
          "sha1": "72c65c6bc0da423067ca909b90817f4080f5e5ff"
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
          "after": "5e1913d8b12aa22eeb59cef19762bfbb3bb1dca3",
          "base_ref": null,
          "before": "0000000000000000000000000000000000000000",
          "commits": [],
          "compare": "https://github.com/stefanberger/test/compare/v0.0.1",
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
            "id": "72c65c6bc0da423067ca909b90817f4080f5e5ff",
            "message": "Initial check-in\n\nSigned-off-by: Stefan Berger <stefanb@linux.ibm.com>",
            "timestamp": "2024-11-19T16:13:50-05:00",
            "tree_id": "0d4dd24e330059a8ba2bd57b5d5b34de4b6c9d38",
            "url": "https://github.com/stefanberger/test/commit/72c65c6bc0da423067ca909b90817f4080f5e5ff"
          },
          "pusher": {
            "email": "stefanb@us.ibm.com",
            "name": "stefanberger"
          },
          "ref": "refs/tags/v0.0.1",
          "repository": {
            "allow_forking": true,
            "archive_url": "https://api.github.com/repos/stefanberger/test/{archive_format}{/ref}",
            "archived": false,
            "assignees_url": "https://api.github.com/repos/stefanberger/test/assignees{/user}",
            "blobs_url": "https://api.github.com/repos/stefanberger/test/git/blobs{/sha}",
            "branches_url": "https://api.github.com/repos/stefanberger/test/branches{/branch}",
            "clone_url": "https://github.com/stefanberger/test.git",
            "collaborators_url": "https://api.github.com/repos/stefanberger/test/collaborators{/collaborator}",
            "comments_url": "https://api.github.com/repos/stefanberger/test/comments{/number}",
            "commits_url": "https://api.github.com/repos/stefanberger/test/commits{/sha}",
            "compare_url": "https://api.github.com/repos/stefanberger/test/compare/{base}...{head}",
            "contents_url": "https://api.github.com/repos/stefanberger/test/contents/{+path}",
            "contributors_url": "https://api.github.com/repos/stefanberger/test/contributors",
            "created_at": 1732050873,
            "default_branch": "main",
            "deployments_url": "https://api.github.com/repos/stefanberger/test/deployments",
            "description": "Testing attestation and SLSA",
            "disabled": false,
            "downloads_url": "https://api.github.com/repos/stefanberger/test/downloads",
            "events_url": "https://api.github.com/repos/stefanberger/test/events",
            "fork": false,
            "forks": 0,
            "forks_count": 0,
            "forks_url": "https://api.github.com/repos/stefanberger/test/forks",
            "full_name": "stefanberger/test",
            "git_commits_url": "https://api.github.com/repos/stefanberger/test/git/commits{/sha}",
            "git_refs_url": "https://api.github.com/repos/stefanberger/test/git/refs{/sha}",
            "git_tags_url": "https://api.github.com/repos/stefanberger/test/git/tags{/sha}",
            "git_url": "git://github.com/stefanberger/test.git",
            "has_discussions": false,
            "has_downloads": true,
            "has_issues": true,
            "has_pages": false,
            "has_projects": true,
            "has_wiki": true,
            "homepage": null,
            "hooks_url": "https://api.github.com/repos/stefanberger/test/hooks",
            "html_url": "https://github.com/stefanberger/test",
            "id": 891170319,
            "is_template": false,
            "issue_comment_url": "https://api.github.com/repos/stefanberger/test/issues/comments{/number}",
            "issue_events_url": "https://api.github.com/repos/stefanberger/test/issues/events{/number}",
            "issues_url": "https://api.github.com/repos/stefanberger/test/issues{/number}",
            "keys_url": "https://api.github.com/repos/stefanberger/test/keys{/key_id}",
            "labels_url": "https://api.github.com/repos/stefanberger/test/labels{/name}",
            "language": null,
            "languages_url": "https://api.github.com/repos/stefanberger/test/languages",
            "license": null,
            "master_branch": "main",
            "merges_url": "https://api.github.com/repos/stefanberger/test/merges",
            "milestones_url": "https://api.github.com/repos/stefanberger/test/milestones{/number}",
            "mirror_url": null,
            "name": "test",
            "node_id": "R_kgDONR4uDw",
            "notifications_url": "https://api.github.com/repos/stefanberger/test/notifications{?since,all,participating}",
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
            "pulls_url": "https://api.github.com/repos/stefanberger/test/pulls{/number}",
            "pushed_at": 1732051057,
            "releases_url": "https://api.github.com/repos/stefanberger/test/releases{/id}",
            "size": 0,
            "ssh_url": "git@github.com:stefanberger/test.git",
            "stargazers": 0,
            "stargazers_count": 0,
            "stargazers_url": "https://api.github.com/repos/stefanberger/test/stargazers",
            "statuses_url": "https://api.github.com/repos/stefanberger/test/statuses/{sha}",
            "subscribers_url": "https://api.github.com/repos/stefanberger/test/subscribers",
            "subscription_url": "https://api.github.com/repos/stefanberger/test/subscription",
            "svn_url": "https://github.com/stefanberger/test",
            "tags_url": "https://api.github.com/repos/stefanberger/test/tags",
            "teams_url": "https://api.github.com/repos/stefanberger/test/teams",
            "topics": [],
            "trees_url": "https://api.github.com/repos/stefanberger/test/git/trees{/sha}",
            "updated_at": "2024-11-19T21:15:19Z",
            "url": "https://github.com/stefanberger/test",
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
        "github_ref": "refs/tags/v0.0.1",
        "github_ref_type": "tag",
        "github_repository_id": "891170319",
        "github_repository_owner": "stefanberger",
        "github_repository_owner_id": "1873348",
        "github_run_attempt": "1",
        "github_run_id": "11921939228",
        "github_run_number": "1",
        "github_sha1": "72c65c6bc0da423067ca909b90817f4080f5e5ff"
      }
    },
    "metadata": {
      "buildInvocationID": "11921939228-1",
      "completeness": {
        "parameters": true,
        "environment": false,
        "materials": false
      },
      "reproducible": false
    },
    "materials": [
      {
        "uri": "git+https://github.com/stefanberger/test@refs/tags/v0.0.1",
        "digest": {
          "sha1": "72c65c6bc0da423067ca909b90817f4080f5e5ff"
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
            49:1e:68:8a:b0:35:01:be:49:68:94:44:a5:d7:26:d7:c6:53:c9:9b
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: O=sigstore.dev, CN=sigstore-intermediate
        Validity
            Not Before: Nov 19 21:18:19 2024 GMT
            Not After : Nov 19 21:28:19 2024 GMT
        Subject:
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:ee:90:13:ec:40:0b:5d:24:17:33:33:88:98:40:
                    9d:82:60:c8:6a:74:d9:85:ab:3d:2d:3a:8d:1b:91:
                    db:53:71:cb:30:4d:88:23:47:2e:11:e7:c7:3a:94:
                    d8:30:b3:9c:f8:d3:43:6d:24:b7:8b:54:91:69:bf:
                    64:45:c7:1e:e3
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                Code Signing
            X509v3 Subject Key Identifier:
                2D:9C:AC:7B:55:C1:1F:2B:77:9B:70:49:7C:9B:18:7B:D5:96:5F:F4
            X509v3 Authority Key Identifier:
                DF:D3:E9:CF:56:24:11:96:F9:A8:D8:E9:28:55:A2:C6:2E:18:64:3F
            X509v3 Subject Alternative Name: critical
                URI:https://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0
            1.3.6.1.4.1.57264.1.1:
                https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.2:
                push
            1.3.6.1.4.1.57264.1.3:
                72c65c6bc0da423067ca909b90817f4080f5e5ff
            1.3.6.1.4.1.57264.1.4:
                Publish
            1.3.6.1.4.1.57264.1.5:
                stefanberger/test
            1.3.6.1.4.1.57264.1.6:
                refs/tags/v0.0.1
            1.3.6.1.4.1.57264.1.8:
                .+https://token.actions.githubusercontent.com
            1.3.6.1.4.1.57264.1.9:
                .vhttps://github.com/slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@refs/tags/v2.0.0
            1.3.6.1.4.1.57264.1.10:
                .(5a775b367a56d5bd118a224a811bba288150a563
            1.3.6.1.4.1.57264.1.11:
github-hosted   .
            1.3.6.1.4.1.57264.1.12:
                .$https://github.com/stefanberger/test
            1.3.6.1.4.1.57264.1.13:
                .(72c65c6bc0da423067ca909b90817f4080f5e5ff
            1.3.6.1.4.1.57264.1.14:
                ..refs/tags/v0.0.1
            1.3.6.1.4.1.57264.1.15:
                ..891170319
            1.3.6.1.4.1.57264.1.16:
                ..https://github.com/stefanberger
            1.3.6.1.4.1.57264.1.17:
                ..1873348
            1.3.6.1.4.1.57264.1.18:
                .Shttps://github.com/stefanberger/test/.github/workflows/publish.yml@refs/tags/v0.0.1
            1.3.6.1.4.1.57264.1.19:
                .(72c65c6bc0da423067ca909b90817f4080f5e5ff
            1.3.6.1.4.1.57264.1.20:
                ..push
            1.3.6.1.4.1.57264.1.21:
                .Hhttps://github.com/stefanberger/test/actions/runs/11921939228/attempts/1
            1.3.6.1.4.1.57264.1.22:
                ..public
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : DD:3D:30:6A:C6:C7:11:32:63:19:1E:1C:99:67:37:02:
                                A2:4A:5E:B8:DE:3C:AD:FF:87:8A:72:80:2F:29:EE:8E
                    Timestamp : Nov 19 21:18:19.451 2024 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:46:02:21:00:BA:EA:EC:BC:41:C5:D0:1F:59:81:9F:
                                19:92:53:F9:E4:73:5A:F5:19:12:F7:44:EF:29:8B:94:
                                9F:58:FD:D0:30:02:21:00:AF:80:4F:5A:F2:3B:41:FF:
                                79:A4:71:16:9F:94:28:0B:E2:D2:98:71:F3:49:56:76:
                                44:96:84:80:BC:20:4A:A7
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:64:02:30:51:10:86:7d:4e:41:15:e9:7d:a1:8c:15:70:8e:
        06:f6:3d:86:20:31:bc:cb:bc:18:7e:83:0e:d4:1b:82:35:c0:
        85:33:0d:62:b8:c8:2f:c6:a6:62:63:ae:69:ef:56:c7:02:30:
        13:80:2f:ba:95:37:26:47:7d:c5:d2:7b:ae:7d:9d:1c:ad:e8:
        f0:53:a3:57:c3:0a:7e:e7:b5:1d:eb:63:32:60:c5:30:21:0c:
        53:3b:41:b0:a7:af:07:83:b7:ca:ed:c3
-----BEGIN CERTIFICATE-----
MIIG9DCCBnugAwIBAgIUSR5oirA1Ab5JaJREpdcm18ZTyZswCgYIKoZIzj0EAwMw
NzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRl
cm1lZGlhdGUwHhcNMjQxMTE5MjExODE5WhcNMjQxMTE5MjEyODE5WjAAMFkwEwYH
KoZIzj0CAQYIKoZIzj0DAQcDQgAE7pAT7EALXSQXMzOImECdgmDIanTZhas9LTqN
G5HbU3HLME2II0cuEefHOpTYMLOc+NNDbSS3i1SRab9kRcce46OCBZowggWWMA4G
A1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAdBgNVHQ4EFgQULZys
e1XBHyt3m3BJfJsYe9WWX/QwHwYDVR0jBBgwFoAU39Ppz1YkEZb5qNjpKFWixi4Y
ZD8wgYQGA1UdEQEB/wR6MHiGdmh0dHBzOi8vZ2l0aHViLmNvbS9zbHNhLWZyYW1l
d29yay9zbHNhLWdpdGh1Yi1nZW5lcmF0b3IvLmdpdGh1Yi93b3JrZmxvd3MvZ2Vu
ZXJhdG9yX2dlbmVyaWNfc2xzYTMueW1sQHJlZnMvdGFncy92Mi4wLjAwOQYKKwYB
BAGDvzABAQQraHR0cHM6Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50
LmNvbTASBgorBgEEAYO/MAECBARwdXNoMDYGCisGAQQBg78wAQMEKDcyYzY1YzZi
YzBkYTQyMzA2N2NhOTA5YjkwODE3ZjQwODBmNWU1ZmYwFQYKKwYBBAGDvzABBAQH
UHVibGlzaDAfBgorBgEEAYO/MAEFBBFzdGVmYW5iZXJnZXIvdGVzdDAeBgorBgEE
AYO/MAEGBBByZWZzL3RhZ3MvdjAuMC4xMDsGCisGAQQBg78wAQgELQwraHR0cHM6
Ly90b2tlbi5hY3Rpb25zLmdpdGh1YnVzZXJjb250ZW50LmNvbTCBhgYKKwYBBAGD
vzABCQR4DHZodHRwczovL2dpdGh1Yi5jb20vc2xzYS1mcmFtZXdvcmsvc2xzYS1n
aXRodWItZ2VuZXJhdG9yLy5naXRodWIvd29ya2Zsb3dzL2dlbmVyYXRvcl9nZW5l
cmljX3Nsc2EzLnltbEByZWZzL3RhZ3MvdjIuMC4wMDgGCisGAQQBg78wAQoEKgwo
NWE3NzViMzY3YTU2ZDViZDExOGEyMjRhODExYmJhMjg4MTUwYTU2MzAdBgorBgEE
AYO/MAELBA8MDWdpdGh1Yi1ob3N0ZWQwNAYKKwYBBAGDvzABDAQmDCRodHRwczov
L2dpdGh1Yi5jb20vc3RlZmFuYmVyZ2VyL3Rlc3QwOAYKKwYBBAGDvzABDQQqDCg3
MmM2NWM2YmMwZGE0MjMwNjdjYTkwOWI5MDgxN2Y0MDgwZjVlNWZmMCAGCisGAQQB
g78wAQ4EEgwQcmVmcy90YWdzL3YwLjAuMTAZBgorBgEEAYO/MAEPBAsMCTg5MTE3
MDMxOTAvBgorBgEEAYO/MAEQBCEMH2h0dHBzOi8vZ2l0aHViLmNvbS9zdGVmYW5i
ZXJnZXIwFwYKKwYBBAGDvzABEQQJDAcxODczMzQ4MGMGCisGAQQBg78wARIEVQxT
aHR0cHM6Ly9naXRodWIuY29tL3N0ZWZhbmJlcmdlci90ZXN0Ly5naXRodWIvd29y
a2Zsb3dzL3B1Ymxpc2gueW1sQHJlZnMvdGFncy92MC4wLjEwOAYKKwYBBAGDvzAB
EwQqDCg3MmM2NWM2YmMwZGE0MjMwNjdjYTkwOWI5MDgxN2Y0MDgwZjVlNWZmMBQG
CisGAQQBg78wARQEBgwEcHVzaDBYBgorBgEEAYO/MAEVBEoMSGh0dHBzOi8vZ2l0
aHViLmNvbS9zdGVmYW5iZXJnZXIvdGVzdC9hY3Rpb25zL3J1bnMvMTE5MjE5Mzky
MjgvYXR0ZW1wdHMvMTAWBgorBgEEAYO/MAEWBAgMBnB1YmxpYzCBiwYKKwYBBAHW
eQIEAgR9BHsAeQB3AN09MGrGxxEyYxkeHJlnNwKiSl643jyt/4eKcoAvKe6OAAAB
k0ZKXzsAAAQDAEgwRgIhALrq7LxBxdAfWYGfGZJT+eRzWvUZEvdE7ymLlJ9Y/dAw
AiEAr4BPWvI7Qf95pHEWn5QoC+LSmHHzSVZ2RJaEgLwgSqcwCgYIKoZIzj0EAwMD
ZwAwZAIwURCGfU5BFel9oYwVcI4G9j2GIDG8y7wYfoMO1BuCNcCFMw1iuMgvxqZi
Y65p71bHAjATgC+6lTcmR33F0nuufZ0crejwU6NXwwp+57Ud62MyYMUwIQxTO0Gw
p68Hg7fK7cM=
-----END CERTIFICATE-----
```
