---
sort: 2
published: true
title: 🚩FOSSLight Scanner Service 
---

# (LGE Only) FOSSLight Scanner Service 

## 개요
{: .left-bar-title}

웹 서비스에서 [FOSSLight Scanner](https://fosslight.org/fosslight-guide/scanner/)로 Source, Binary, Dependency를 분석합니다. 결과는 [FOSSLight Report](https://fosslight.org/hub-guide/learn/2_fosslight_report.html)로 만들어집니다.

- URL : [http://fs.lge.com](http://fs.lge.com)
- 분석 항목
    - [FOSSLight Source Scanner](https://fosslight.org/fosslight-guide/scanner/2_source.html)
    - [FOSSLight Binary Scanner](https://fosslight.org/fosslight-guide/scanner/3_binary.html)
    - [FOSSLight Dependency Scanner](https://fosslight.org/fosslight-guide/scanner/1_dependency.html)
- 지원하는 package manager : npm, pypi, maven, pub, go, nuget, cargo, swift, carthage
- 그 외 package manager는 검증 중입니다.
- 지원하지 않는 항목
    - [FOSSLight Android Scanner](https://fosslight.org/fosslight-guide/android/)
    - [FOSSLight Yocto Scanner](https://fosslight.org/fosslight-guide/yocto/)


## 사용 방법
{: .left-bar-title}

### 로그인
{: .specific-title}

[http://fs.lge.com](http://fs.lge.com)에서 AD 계정 ID와 비밀번호를 입력합니다.

![log-in](images/7_fl_ss_login.png){: .styled-image}

### Create a Project
{: .specific-title}

1. 우측 상단 **New Project**를 눌러 프로젝트를 만듭니다.

![New Project](images/7_fl_ss_newproject.png){: .styled-image}

2. **Create a Project**에 아래 항목을 입력합니다.

![Creat a Project](images/7_fl_ss_create_project.png){: .styled-image}

#### 프로젝트
{: .under-bar-title}

| 항목 | 입력 |
|:-----|:-----|
| **Name** | 프로젝트 이름 |
| **Inputs** | 분석을 진행하는데 필요한 정보. |
| **View Permission** | **Public**: 누구나 프로젝트를 조회 가능    **Private**: 권한이 있는 사용자만 조회 가능 |

#### Inputs
{: .under-bar-title}

분석할 소스를 하나 고릅니다.

| 방식 | 입력 |
|:-----|:-----|
| **Upload files** | 분석할 파일 1개로 압축해 업로드 합니다. |
| **Download URLs** | wget 또는 git clone으로 받을 수 있는 주소입니다. |

<div class="note">업로드는 최대 3GB까지 가능합니다.</div>

공개 저장소 (**Public**)
예시)
- wget : `github.com/LGE-OSS/example/archive/refs/tags/v1.0.0.zip`
- git clone : `github.com/LGE-OSS/example`

비공개 저장소 (**Private Git**)

| 주소 | 입력 |
|:-----|:-----|
| **http://** 또는 **https://** | user name과 PAT |
| **ssh://** | 화면에 나온 ssh key를 복사해 private git repository에 등록합니다. |

<div class="note">github와 bitbucket은 ssh 대신 PAT를 사용합니다.</div>

![ssh](images/7_fl_ss_ssh.png){: .styled-image}

#### Pipeline
{: .under-bar-title}

| 값 | 분석 범위 |
|:---|:----------|
| Scan_all | Source, Binary, Dependency |
| Source | Source code만 |
| Binary | Binary만 |
| Dependency | Dependency만 |

#### Pipeline options
{: .under-bar-title}

선택 사항입니다.

| 옵션 | 내용 |
|:-----|:--------|
| Analyze dependencies recursively | 최상위 디렉토리뿐 아니라 하위 디렉토리의 manifest까지 찾아 dependency를 분석합니다. **Enable recursive analysis**를 선택합니다. |
| Package Manager Environment | 특정 버전의 패키지 매니저로 분석합니다. 언어 또는 패키지 매니저를 고른 뒤 버전을 선택합니다. |


### 분석 결과
{: .specific-title}

3.0.0부터 분석이 끝나면 프로젝트 화면의 개수를 눌러 결과를 엽니다. 왼쪽 트리와 오른쪽 OSS 표에서 검출 내용을 확인한 뒤 Identify 할 수 있습니다.

**Identify**는 스캐너가 분석한 결과를, 확인한 OSS 이름·버전·라이선스·Download location·Comment·Exclude로 수정하는 기능입니다.     
프로젝트를 다시 분석해도 같은 Path(Source, Binary) 또는 같은 purl(Dependency)이면 Scan 결과 대신 수정한 Identified 정보가 나옵니다.     

Creator와 Editor만 Identify 할 수 있습니다.

<div class="note">분석이 실행 중이거나 프로젝트가 archived이면 수정할 수 없습니다.</div>

![analysis_result](images/7_fl_ss_v2_summary.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **Dependency** | 검출된 패키지 수입니다. 숫자를 누르면 Dependency 트리가 열립니다. |
| 2 | **Source** | OSS가 검출된 소스 파일 수입니다. 숫자를 누르면 Source 파일 트리가 열립니다. |
| 3 | **Binary** | 바이너리 파일 수입니다. 숫자를 누르면 Binary 파일 트리가 열립니다. 개수가 0이면 열리지 않습니다. |
| 4 | **FOSSLight Report** | Hub Identification에 올리는 리포트입니다. Identify를 저장한 적이 있으면 확인한 값이 반영되고, 저장 전이면 스캐너 결과입니다. |
| 5 | **AI** | 분석 요약, 위험도, 대응 방안입니다. |
| 6 | **Log** | Pipelines에서 실행 건 옆 아이콘입니다. 그 실행의 로그를 받습니다. 프로젝트 목록의 Download에서도 Log와 리포트를 받을 수 있습니다. |
| 7 | **Files** | 업로드한 파일과 폴더입니다. 항목을 누르면 파일 트리가 열립니다. Dependency 패키지는 이 목록에 없고 1번에서 확인합니다. |

#### 결과 화면
{: .specific-title}

프로젝트 상단의 각 분석 개수를 누르면 아래 화면이 열립니다.     
위 탭으로 Dependency, Source, Binary, Source + Binary를 바꿉니다.     
Source와 Binary를 오갈 때는 보고 있던 경로와 필터가 유지됩니다.    

![source_explorer](images/7_fl_ss_v2_source.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **결과 탭** | Dependency, Source, Binary, Source + Binary입니다. 개수는 패키지 수, OSS가 있는 소스 파일 수, 바이너리 파일 수, 그 둘을 합친 수입니다. 개수가 0인 탭은 선택할 수 없습니다. |
| 2 | **Filter by name** | 이미 불러온 항목 중 이름에 입력한 글자가 있는 것만 남깁니다. |
| 3 | **Only with OSS** | Source, Binary 트리에서 OSS가 있는 파일만 보여 줍니다. 끄면 검출이 없는 파일도 나옵니다. |
| 4 | **접기 / 펼치기** | 불러온 폴더를 모두 접거나 펼칩니다. 트리와 오른쪽 영역 사이 경계를 끌면 폭이 바뀝니다. |
| 5 | **상태 점** | 이름 옆 점입니다. 파란색은 Scanned, 노란색은 Identified, 노란색이 반만 채워지면 Partly identified입니다. 점에 마우스를 올리면 상태가 글로 나옵니다. |
| 6 | **폴더 숫자** | 그 아래에 OSS가 있는 파일 수입니다. |
| 7 | **Licenses** | 선택한 폴더 아래에서 검출된 라이선스입니다. 막대와 칩으로 보여 주며, 순서는 Copyleft, Proprietary, Unclassified, Weak Copyleft, Permissive, Proprietary Free입니다. |
| 8 | **라이선스 칩** | 이름을 누르면 그 라이선스가 있는 경로만 남습니다. 숫자를 누르면 그 라이선스가 있는 파일 목록이 열립니다. 긴 목록은 **+ more**로 펼칩니다. 선택한 라이선스는 트리 위 칩에서 지웁니다. |
| 9 | **Edit** | 체크한 행을 한 번에 수정하는 창을 엽니다. |
| 10 | **Save** | 칸에 직접 입력한 값을 저장합니다. |
| 11 | **By folder / All files** | By folder는 선택한 폴더 바로 아래의 폴더와 파일입니다. All files는 모든 파일입니다. |
| 12 | **Identified only** | 상태가 Identified인 행만 남깁니다. |

#### OSS Table
{: .under-bar-title}

칸 아래 검색은 내용의 일부만 맞아도 되고 대소문자를 구분하지 않습니다. 여러 칸을 함께 쓰면 모든 검색에 맞는 행만 남습니다.

![oss_table](images/7_fl_ss_v2_oss_table.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **행 선택** | 헤더의 체크박스는 지금 페이지의 행을 모두 선택합니다. |
| 2 | **Path** | 파일이 있는 경로입니다. |
| 3 | **OSS Name** | Open Source Software 이름입니다. |
| 4 | **OSS Version** | Open Source Software 버전입니다. |
| 5 | **License** | **...** 버튼으로 FOSSLight 라이선스 목록을 엽니다. 여러 개를 고르면 쉼표로 이어 저장됩니다. |
| 6 | **Download location** | OSS 소스 코드를 받을 수 있는 URL입니다. |
| 7 | **Copyright** | Scanned 값 그대로입니다. Identify로 고치지 않습니다. 칸에 마우스를 올리면 모든 Copyright를 볼 수 있고, 3줄 이상이면 클릭해 복사합니다. |
| 8 | **Exclude** | 체크하면 그 행은 FOSSLight Report에서 빠집니다. |
| 9 | **Comment** | 이 행에 남기는 메모입니다. |
| 10 | **folder rule** | 폴더 행을 수정해 저장하면, 그 아래에서 이미 OSS가 검출된 경로가 같은 값을 받습니다. 파일에 직접 저장한 값이 우선합니다. 물려받은 행에는 **inherited**가 붙습니다. OSS가 없는 파일에는 적용되지 않습니다. |
| 11 | **정보 아이콘** | 그 경로를 Identify 했다는 표시입니다. |

#### Copyright Tab
{: .under-bar-title}

![copyright](images/7_fl_ss_v2_copyright.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **Copyright** | Copyright를 확인하는 메뉴입니다. |
| 2 | **Copy** | 화면에 보이는 Copyright를 모두 복사합니다. |
| 3 | **검색** | 입력한 글자가 있는 항목만 남깁니다. |
| 4 | **COUNT** | 그 문장이 나온 파일 수입니다. Dependency에서는 패키지 수입니다. 문장을 누르면 그 문장이 있는 항목만 남습니다. |
| 5 | **페이지당 개수** | 한 페이지에 보여줄 Copyright 수입니다. |

#### Dependency Tree
{: .under-bar-title}

![dependency_tree](images/7_fl_ss_v2_dependency.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **By dep. / All dep.** | By dep.은 Direct 아래 패키지에서 종속 관계를 봅니다. All dep.은 Direct, Transitive, Root package 그룹으로 패키지를 나열하고, 같은 패키지는 한 번만 보여 줍니다. |
| 2 | **Direct** | Direct 패키지입니다. Transitive, Root package도 같은 트리에 있습니다. |
| 3 | **패키지 수** | 그 아래에 있는 패키지 수입니다. |
| 4 | **Licenses** | 선택한 그룹의 라이선스입니다. 결과 화면 7과 같습니다. |
| 5 | **라이선스 칩** | 결과 화면 8과 같습니다. |

#### Dependency OSS Table
{: .under-bar-title}

![dependency_table](images/7_fl_ss_v2_dependency_table.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **행 선택** | 행을 선택합니다. |
| 2 | **Purl** | 패키지 URL입니다. 재분석 시 같은 purl이면 Identified 정보가 다시 붙습니다. |
| 3 | **OSS Name** | OSS Table과 같습니다. |
| 4 | **OSS Version** | OSS Table과 같습니다. |
| 5 | **License** | OSS Table과 같습니다. |
| 6 | **Download Location** | OSS Table과 같습니다. |
| 7 | **Copyright** | OSS Table과 같습니다. |
| 8 | **Exclude** | OSS Table과 같습니다. |
| 9 | **Identified only** | 결과 화면 12와 같습니다. Identified인 행만 남깁니다. |
| 10 | **관계 배지** | Direct, Transitive, Root package 중 하나입니다. |
| 11 | **정보 아이콘** | 그 패키지를 Identify 했다는 표시입니다. |

#### 파일 카드
{: .under-bar-title}

- Source, Binary에서는 OSS 정보와 함께 Code에서 스캐너가 검출한 근거를 확인합니다.
- Dependency에서는 OSS 정보와 함께 **Depends on**, **Required by**로 그 패키지의 의존 관계를 확인합니다.

![file_oss](images/7_fl_ss_v2_file.png){: .styled-image}

| 번호 | 이름 | 내용 |
|:----:|:-----|:--------|
| 1 | **Full viewer** | 파일 세부 내용을 엽니다. |
| 2 | **다운로드** | 파일을 받습니다. |
| 3 | **Identified / Scanned** | Identified는 스캐너 값과 다르게 저장한 상태입니다. Scanned는 스캐너 값 그대로입니다. |
| 4 | **OSS name** | Open Source Software 이름입니다. |
| 5 | **Version** | Open Source Software 버전입니다. |
| 6 | **License** | 오른쪽 **...** 로 라이선스 목록을 열어 사용한 라이선스를 고릅니다. |
| 7 | **Download location** | OSS 소스 코드를 받을 수 있는 URL입니다. |
| 8 | **Comment** | 이 항목에 남기는 메모입니다. |
| 9 | **Copyright** | Scanned 값입니다. Identify로 고치지 않습니다. |
| 10 | **Exclude from the report** | 표의 Exclude와 같습니다. 체크하면 리포트에서 빠집니다. |
| 11 | **Save** | 카드에서 수정한 값을 저장합니다. |
| 12 | **Code** | 스캐너가 검출한 OSS 정보의 근거입니다. |
