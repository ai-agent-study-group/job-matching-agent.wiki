# Wiki 작성법

이 위키는 GitHub Wiki로 운영합니다. 웹에서 바로 고치거나, 로컬에 clone해 여러 문서를 한 번에 작업할 수 있습니다. PR은 없고 저장하면 바로 반영됩니다.

## 웹에서 수정

1. 페이지 오른쪽 위 **Edit**를 누릅니다.
2. Markdown으로 작성하고 **Save Page**를 누릅니다.
3. 새 문서는 오른쪽 위 **New Page**로 만듭니다.

## 사이드바(목차) 수정

- 왼쪽 목차는 `_Sidebar` 페이지입니다. 위키의 `_Sidebar`를 Edit해서 고칩니다.
- 링크는 `[[페이지 제목]]` 형식입니다. 제목의 띄어쓰기는 파일 이름에서 `-`로 바뀝니다. 예: `[[구조 BE]]` → 파일 `구조-BE.md`.
- 직군별 문서는 사이드바의 해당 직군 아래에 추가합니다.

## 로컬에서 작업 (여러 문서 한 번에)

여러 문서를 한꺼번에 고칠 때는 위키 저장소를 clone해서 작업합니다.

```
git clone https://github.com/ai-agent-study-group/job-matching-agent.wiki.git
```

- 파일 이름은 `페이지 제목.md`이며 띄어쓰기는 `-`로 씁니다.
- 수정 후 아래로 올립니다. master에 바로 반영됩니다.

```
git add .
git commit -m "docs: update wiki"
git push origin master
```

## 이미지

- `assets/` 폴더에 넣고 `![설명](assets/경로)`로 참조합니다.
- SVG는 raw GitHub에서 렌더되지 않으므로 반드시 위키 저장소의 `assets/`에 함께 올립니다.

## 회의록

- 제목은 `YYYY-MM-DD 회의` 형식입니다. 파일은 `YYYY-MM-DD-회의.md`.
- [[회의록 양식]]을 복사해 작성하고 [[회의기록]] 목록과 사이드바에 추가합니다.
