# Local Setup

Verified on Windows 11 (amd64) on 2026-12-17.

## Required versions

| Tool | Version |
|------|---------|
| Java | 21.0.7 LTS (Oracle) |
| Maven | 3.10.3 |
| Docker | 29.10.2 |
| Git | 2.45.1.windows.1 |

## Verification output

### `java -version`

```
java version "21.0.7" 2025-04-15 LTS
Java(TM) SE Runtime Environment (build 21.0.7+8-LTS-245)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.7+8-LTS-245, mixed mode, sharing)
```

### `mvn -v`

```
Apache Maven 3.10.3 (4234abdc589185140e07bdddc1df8641e20288df)
Java version: 21.0.7, vendor: Oracle Corporation
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

### `docker --version`

```
Docker version 29.10.2, build 57d3ebd
```

### `docker run hello-world`

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Docker Desktop needs hardware virtualization (Intel VT-x or AMD SVM) enabled in BIOS/UEFI. If the engine shows "Engine stopped", check that setting first.

## LLM API key

The key lives in a local `.env` file at the repo root. `.env` is listed in `.gitignore` and is never committed. Do not paste the key into issues, pull requests, or docs.

Variable names used by the project (values are not recorded here):

```
GEMINI_API_KEY=
```

Provider: Google Gemini, using a free-tier key from Google AI Studio (no billing account). This differs from the plan, which suggests OpenAI or Anthropic, because those APIs need prepaid credit. Free-tier requests may be used by Google to improve its products, so only fake logs and runbooks are sent. Check that the free tier covers embeddings before Session 31.
