---
published: true
title: "  ㄴ Identify 기능"
---

# Identify 기능이란?

## 목차
{: .left-bar-title}

- [Identify 기능](#identify-기능)
  - [Column별 작성할 내용](#fields)
  - [상태(Status)](#상태status)
- [Identify 기능 사용 절차](#identify-기능-사용-절차)
  - [1. 결과 화면으로 이동](#1-결과-화면으로-이동)
  - [2. 수정할 OSS를 확인](#2-수정할-oss를-확인)
  - [3. OSS 정보를 변경하는 방법](#3-oss-정보를-변경하는-방법)
    - [3-1. 1개의 파일/패키지만 수정하는 방법](#3-1-1개의-파일패키지만-수정하는-방법)
    - [3-2. 여러 행을 한 번에 수정하는 방법](#3-2-여러-행을-한-번에-수정하는-방법)
    - [3-3. Folder Rule - 폴더에 같은 값을 적용하는 방법](#3-3-folder-rule---폴더에-같은-값을-적용하는-방법)
      - [Folder Rule 우선순위](#folder-rule-우선순위)
    - [3-4. 라이선스 수정 방법](#3-4-라이선스-수정-방법)
  - [4. Identified 정보를 되돌리는 법](#identify-reset)
  - [5. Report를 FOSSLight Hub에 Upload](#5-report를-fosslight-hub에-upload)
  - [재분석할 경우](#rescan)



## Identify 기능
{: .left-bar-title}

- FOSSLight Scanner는 오픈 소스를 분석한 결과를 보여 줍니다. 다만 검출 결과( 특히 Source 분석)에는 해당 오픈 소스가 실제로 사용되지 않은 다른 오픈 소스로 잘못 판단될 수도 있습니다. **Identify 기능은 사용자가 이를 실제로 사용된 오픈 소스 정보로 수정하는 기능입니다.**
- 수정 가능한 정보는 OSS Name, OSS Version, License, Download location, Comment, Exclude입니다.    
  - Copyright는 Scanned 정보 그대로 유지하기 위해 수정할 수 없습니다.
- Identified 정보는 Source와 Binary에서는 경로(path)를, Dependency에서는 purl을 key로 저장됩니다.     
    - 즉, 같은 프로젝트를 다시 분석하면 그 경로나 purl에 저장해 둔 Identified 정보가 나옵니다.    
    - 새 분석의 Scanned 정보가 이전과 다르면 자동으로 적용되지 않습니다.     
        - 이 때의 처리 방법은 [재분석할 경우](#rescan)를 참고하시기 바랍니다.

분석이 대기 중이거나 실행 중일 때, 또는 프로젝트가 archived이면 Identify 할 수 없습니다.

### Column별 작성할 내용
{: #fields .under-bar-title}


| Column명           | 작성할 내용                                               |
| ----------------- | ---------------------------------------------------- |
| OSS Name          | 실제 사용한 OSS 이름입니다.                                    |
| OSS Version       | 저장소 Tag에서 확인할 수 있는 버전입니다.                            |
| License           | 확인한 라이선스입니다. 여러 개는 쉼표로 적습니다. 순서만 바뀐 것은 변경으로 보지 않습니다. |
| Download location | 소스 코드를 받을 수 있는 URL입니다.                               |
| Comment           | 메모용 커멘트를 작성할 수 있습니다.                                 |
| Exclude           | 체크하면 그 행은 FOSSLight Report에 Exclude로 작성됩니다.          |
| Copyright         | Copyright는 Scanned 정보를 유지하므로 수정할 수 없습니다.             |


- 수정하지 않고 **Save**를 누르면 그 Column은 Scanned 정보로 남습니다. 
- 내용을 지우고 저장하면 그 값을 지운 것으로 남습니다.
- Identified 정보를 이전 Scanned 정보와 같게 다시 저장하거나 **Reset**하면 Identified 표시가 사라지고 Scanned로 돌아갑니다.
- 한 경로에서 OSS가 2개 이상 검출되면 각각의 OSS로 따로 표기됩니다.



### 상태(Status)
{: .under-bar-title}

Identify 적용 상태는 화면에 보이는 값이 Scanned 정보와 같은지로 정해집니다. 상태 점에 마우스를 올리면 상태를 확인할 수 있습니다.

| 상태 | 표시 | 설명 |
|:---|:---|:---|
| Scanned | 파란색 점 | 화면에 보이는 값이 이번 분석 결과와 동일합니다. |
| Identified | 노란색 점 | Identified 정보가 적용 중입니다. OSS 카드에는 Identified 또는 Scanned 태그가 표기됩니다. |
| Partly identified | 노란색이 반만 채워진 점 | 폴더에서만 나타납니다. 하위 경로에서 OSS가 있는 파일 중 일부만 Identified이고, 그 폴더에는 Folder rule이 없습니다. |
| 상태 점 없음 | 점 없음 | OSS가 없는 파일이며 Folder rule 적용도 받지 않습니다. |
- 폴더에 Folder rule이 있거나, 하위 경로에 OSS가 있는 파일이 모두 Identified면 폴더 점은 노란색입니다.
- Path 또는 Purl 옆 `Identified` 아이콘은 그 경로나 패키지에 저장한 Identified 정보가 있다는 표시입니다.



## Identify 기능 사용 절차
{: .left-bar-title}

분석이 끝난 프로젝트에서 결과를 확인하고, 수정한 OSS 정보를 저장하는 절차입니다.

### 1. 결과 화면으로 이동
{: .specific-title}

- 프로젝트 화면에서 Dependency, Source, Binary 개수를 누릅니다.     
- Source와 Binary는 경로로 파일을 찾고, Dependency는 purl로 패키지를 찾습니다.    
- 경로(path) 기반의 Source와 Binary 탭을 이동할 때에는 화면에 적용 중인 경로와 필터가 유지됩니다.

![결과 개수](images/identify_open_results.png){: .styled-image}

빨간 네모가 결과 화면으로 들어가는 개수입니다. Dependency, Source, Binary 숫자를 누릅니다.

### 2. 수정할 OSS를 확인
{: .specific-title}

1. (Source, Binary 탭에서만) **Only with OSS**를 켜면 OSS가 검출된 파일만 트리에 나옵니다. 끄면 검출이 없는 파일도 나옵니다. 검출이 없는 파일에는 Folder rule이 적용되지 않습니다.
2. 폴더를 누르면 바로 아래 폴더와 파일이 표에 나옵니다. 더 하위 파일까지 보려면 **All files**를 누릅니다.
3. Column 아래 검색은 내용의 일부만 맞아도 되고 대소문자를 구분하지 않습니다. 여러 Column을 함께 쓰면 모든 검색에 맞는 행만 남습니다.

- Dependency 탭에서는 패키지를 선택하면 같은 OSS Column과 함께 **Depends on**, **Required by** 정보를 볼 수 있어 패키지 간 의존 관계를 확인할 수 있습니다.

![OSS 찾기](images/identify_find_oss.png){: .styled-image}

**Only with OSS**, 트리의 폴더, **All files**, Column 검색창이 이 단계에서 누르거나 입력하는 곳입니다.

![의존 관계](images/identify_dependency.png){: .styled-image}

패키지를 누르면 **Depends on**과 **Required by**에서 그 패키지가 의존하는 대상과, 그 패키지를 쓰는 대상을 볼 수 있습니다.

### 3. OSS 정보를 변경하는 방법
{: .specific-title}

#### 3-1. 1개의 파일/패키지만 수정하는 방법
{: .under-bar-title}

File(Source/Binary) 또는 Package(Dependency) 하나를 누릅니다.

1. OSS 카드에서 값을 수정합니다. 수정할 Column은 [Column별 작성할 내용](#fields)과 같습니다. License는 Column에 직접 적거나 오른쪽 **...** 로 목록에서 고릅니다.
2. 사용되지 않은 OSS라면 **Exclude from the report**를 체크합니다.
3. **Save**를 누릅니다. 화면이 다시 열리고 상태가 바뀝니다.

![파일 카드](images/identify_file_card.png){: .styled-image}

카드에서 값을 고치고, License 옆 **...** 로 목록을 열 수 있습니다. 리포트에서 빼려면 **Exclude from the report**를 체크한 뒤 **Save**를 누릅니다. Copyright는 수정할 수 없습니다.

- **Code**는 Scanned 정보를 토대로 매칭된 곳을 강조해서 보여 줍니다. 
- Identified 정보는 새로 매칭되지 않습니다.
- 카드의 **Reset**은 이 카드에 직접 저장한 Identified 정보를 지우고 Scanned 정보로 되돌립니다. 그 카드의 체크박스를 선택해야 Reset이 켜집니다.     
- 사용 방법은 [Reset](#identify-reset)과 같습니다.



#### 3-2. 여러 행을 한 번에 수정하는 방법
{: .under-bar-title}

여러 파일이나 패키지를 동일한 정보로 일괄 수정할 때 사용하는 방법입니다.

1. OSS Table에서 수정할 행의 체크박스를 선택합니다. 헤더의 체크박스는 그 페이지의 행을 모두 선택할 수 있습니다.
2. **Edit**를 누릅니다.
3. 수정할 항목을 체크하고 값을 적습니다. 체크하지 않은 항목은 선택된 행에서 그대로 둡니다.
4. 값을 지우려면 그 항목을 체크하고 Column을 비웁니다. Exclude는 **Exclude**(전체 Exclude 처리) 또는 **Include**(전체 Exclude 해제) 중 하나를 선택합니다.
5. **Change**를 누르면 선택한 모든 행에 바로 저장됩니다.

![행 선택](images/identify_bulk_select.png){: .styled-image}

수정할 행을 체크하면 **Edit**가 켜집니다.

![일괄 수정](images/identify_bulk_dialog.png){: .styled-image}

바꿀 항목만 체크합니다. License는 **...** 로 고르고, Exclude는 **Exclude** 또는 **Include**를 고릅니다. **Change**를 누르면 선택한 행에 바로 저장됩니다.

#### 3-3. Folder Rule - 폴더에 같은 값을 적용하는 방법
{: .under-bar-title}

한 폴더 아래 모든 파일에 같은 OSS 정보를 적용할 때 씁니다. Dependency에는 이 규칙이 없습니다.

1. Source 또는 Binary 탭에서 Folder rule을 적용할 폴더를 확인합니다.
2. 해당 폴더 행에 적용할 값을 작성한 뒤 저장하면 해당 폴더에 **Folder rule**이 적용됩니다.
3. 해당 폴더 하위에 OSS가 있는 경로는 적용된 값으로 변경되고 **inherited**가 붙습니다.

OSS가 없는 파일과 Dependency 패키지에는 적용되지 않습니다.

![Folder rule](images/identify_folder_rule.png){: .styled-image}

폴더 행에 값을 적고 **Save**를 누르면 그 행에 **folder rule**이 붙습니다.

![inherited](images/identify_folder_inherited.png){: .styled-image}

그 폴더 아래에서 OSS가 있는 경로는 같은 값을 받고 **inherited**가 붙습니다. 파일 행에 직접 저장한 값에는 inherited가 붙지 않습니다.

##### Folder Rule 우선순위

1. 처음에 보이는 값은 최근 분석의 Scanned 정보입니다.
2. 더 상위 폴더에도 규칙이 있으면, 그 경로에서 가장 가까운 상위의 Folder rule만 적용됩니다. 규칙은 합쳐지지 않습니다.
3. 파일 행에 직접 저장한 Identified 정보가 있으면 그 정보가 최종입니다. 그 행에는 inherited가 붙지 않습니다.

- 규칙을 풀려면 그 폴더 행에 이전 Scanned 정보를 다시 저장하거나 **Reset**합니다. 아래 폴더의 규칙을 모두 풀면 더 위 폴더의 Folder rule이 다시 보입니다.
- 적용된 Folder rule은 다시 분석해도 유지됩니다. 
- 한 파일의 Scanned 정보가 바뀌어도 Folder rule 자체는 재분석 경고 대상이 아닙니다. 파일 행에 직접 저장한 Identified 정보만 [재분석할 경우](#rescan)에 확인을 받습니다.



#### 3-4. 라이선스 수정 방법
{: .under-bar-title}

OSS Table과 OSS 카드에서는 **...** 를 바로 누릅니다.    

- Bulk Edit에서는 License Column의 체크박스를 선택한 뒤에 **...** 가 활성화 됩니다.

1. **Filter the list**에 글자를 넣어 검색합니다.
2. 목록에서 하나 이상을 선택합니다. 목록에 없는 라이선스는 License Column에 직접 작성합니다.
3. **Apply**를 누르면 선택된 라이선스가 Column에 들어갑니다.
4. 이어서 **Save** 또는 **Change**로 저장합니다.

![라이선스 목록](images/identify_license.png){: .styled-image}

### 4. Identified 정보를 되돌리는 법
{: #identify-reset .specific-title}

- 저장된 Identified 정보를 지우고 Scanned 정보로 되돌립니다.

OSS Table에서 되돌릴 행을 선택합니다. OSS 카드에서는 해당 OSS의 체크박스를 선택합니다. 그 행에 직접 저장한 Identified 정보가 있을 때만 **Reset**이 활성화됩니다.

![Reset 버튼](images/identify_reset.png){: .styled-image}

1. **행 선택** : Identified 행을 선택하면 **Reset** 버튼이 활성화됩니다.
2. **Reset** : Scanned 정보로 되돌리기 위한 팝업 창이 열립니다.

![Reset 비교](images/identify_reset_dialog.png){: .styled-image}

1. **비교** : 노란색은 현재 Identified 정보이고, 회색은 돌아갈 Scanned 정보입니다.
2. **Cancel** : 되돌리지 않고 팝업 창을 닫습니다.
3. **Reset** : 비교 창의 Scanned 정보로 되돌아가고 상태가 Scanned로 바뀝니다.

- 변경할 정보가 없는 Scanned 행이 같이 선택되어도 변경되지 않습니다.    
- 폴더 행을 Reset하면 그 규칙과, 규칙이 적용되던 하위 경로가 함께 돌아갑니다.
- 더 상위 폴더의 규칙이 있으면 그 값이 다시 적용됩니다.



### 5. Report를 FOSSLight Hub에 Upload
{: .specific-title}

- 프로젝트 화면의 **FOSSLight Report**는 FOSSLight Hub에서 Identification 단계에 업로드하는 파일입니다. 
  - 파일명은 **fosslight_report_YYMMDD_{UUID 앞 8글자}.xlsx**입니다.
- 적용 중인 Identified 정보가 있으면 그 정보가 반영된 리포트를 받습니다.
- Identified 정보가 하나도 없으면 Scanned 정보 그대로의 리포트를 받습니다.
- Identified 정보를 이전 Scanned 정보와 같게 되돌려 저장 기록이 모두 사라지면, 이후 다운로드는 다시 Scanned 정보 그대로의 리포트입니다.
- 받은 파일을 [FOSSLight Hub Identification](https://fosslight.org/hub-guide/tutorial/1_project/2_Identification/)에 업로드합니다.

![FOSSLight Report](images/identify_report.png){: .styled-image}

프로젝트 화면에서 **FOSSLight Report**를 누르면 리포트가 받아집니다.

### 재분석할 경우
{: #rescan .left-bar-title}

- 같은 프로젝트를 다시 분석하면, 같은 경로의 파일과 같은 purl의 패키지에는 저장해 둔 Identified 정보가 다시 보입니다.
- OSS Name, OSS Version, License, Download location, Comment, Exclude의 Scanned 정보가 이전 분석과 모두 같을 때만 Identified 정보가 자동으로 적용됩니다.     
  - **하나라도 달라지면 화면은 새 Scanned 정보를 보여주고, 표 위에 경고가 나옵니다.**

![재분석 경고](images/identify_held.png){: .styled-image}

1. **경고**
  - 재분석 후 적용되지 않은 건수입니다.  
  - `재분석 후 N건의 Identified 값이 적용되지 않았습니다. Scanned 값이 이전과 달라졌습니다.`
2. **해당 항목 보기**
  - 적용되지 않은 행만 엽니다.
  - 문구는 `적용되지 않은 N건만 표시하고 있습니다.`로 바뀌고, 버튼은 **전체 목록 보기**가 됩니다.
3. **경고 아이콘**
  - OSS Name 앞의 아이콘입니다.
    - 이전 Scanned 정보, 새 Scanned 정보, Identified 정보를 비교합니다.
    - 여기서 처리하기 전에는 그 행의 Identified 정보가 적용되지 않습니다.

![재분석 비교](images/identify_held_dialog.png){: .styled-image}

#### 재분석 후 어떤 값을 쓸지 선택하기
같은 프로젝트를 다시 분석했을 때, 스캐너가 분석한 정보와가 이전 분석의 정보와 달라지면 경고가 표시됩니다. 
`적용되지 않은 Identify 결과` 창에서 이번 스캔 결과를 쓸지, Identified 정보를 유지할지 선택할 수 있습니다.    
- Scanned 정보: 스캐너가 분석한 결과입니다. 새 스캔에서 달라진 값은 굵게 표시됩니다.
- Identified 정보: 사용자가 직접 수정해 저장한 값입니다. 비교 창 아래에서 저장한 사람과 시간을 확인할 수 있습니다.


##### 어떤 버튼을 누르면 되나요?
- **새 Scanned 정보 적용**: 이번 스캔 결과를 사용합니다. 기존에 직접 수정해 둔 값은 삭제됩니다.
- **Identified 정보 적용**: 
    - 직접 입력한 Identified 정보를 계속 사용합니다. 
    - 다음 재분석에서는 이번 스캔 결과를 기준으로 변경 여부를 확인합니다.
- **닫기**: 현재 작성된 Identified 값은 변경하지 않고 창을 닫습니다.

##### 재분석 후에도 유지되는 것은 무엇인가요?
- **이번 스캔 결과에 없는 파일이나 패키지**
    - 과거 분석에서는 존재하던 경로 또는 purl이 이번 분석에 없으면 경고 건수에 표시되지 않습니다. 
    - 기록이 삭제된 것은 아니며, 나중에 같은 경로나 purl이 다시 나오면 표시됩니다.
- **이번에 분석하지 않은 종류의 수정값**
    - Source, Binary, Dependency 중 하나만 다시 분석하면 화면에는 그 분석 결과만 나타납니다. 
    - 예를 들어, Source만 다시 분석해도 Dependency에서 Identified된 정보는 저장되어 있지만 분석 결과로 보이지는 않습니다.
