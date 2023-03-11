## border, font 일관성

Chakra-UI가 제공하는 컴포넌트들과 border를 비슷하게 만들어서 일관성 있는 디자인을 유지하려고 했다.

폰트 관련 속성도 inherit으로 덮어써서 React-Quill이 제공하던 폰트를 쓰지 않고 앱 전반적으로 동일한 폰트를 사용하도록 만들었다.

```css
.custom-editor {
  --editor-border-color: rgb(226, 232, 240);
  --editor-border-radius: 0.375rem;
}

.custom-editor .ql-toolbar {
  font-family: inherit;
  border-color: var(--editor-border-color);
  border-top-left-radius: var(--editor-border-radius);
  border-top-right-radius: var(--editor-border-radius);
}

.custom-editor .ql-container {
  font-family: inherit;
  font-size: inherit;
  border-color: var(--editor-border-color);
  border-bottom-left-radius: var(--editor-border-radius);
  border-bottom-right-radius: var(--editor-border-radius);
}
```

## 에디터 높이 조절

에디터를 감싸는 외부 컨테이너의 높이를 100%로 채우도록 만들었다.

외부 컨테이너의 높이를 이용해 에디터 영역의 높이를 결정할 수 있게 만들면 편할 것 같아서 그렇게 만들었다.

- 예를 들면,

  ```tsx
  <Box height="560px">
    <Editor value={introduction} onChange={setIntroduction} />
  </Box>
  ```

에디터의 구조는 다음과 같다.

- `.custom-editor`
  - `.ql-toolbar`
  - `.ql-container`

에디터가 외부 컨테이너(위 예시의 Box 컴포넌트)의 높이를 100%로 채우도록 `.custom-editor`에 `height: 100%;` 속성을 추가했다.

에디터가 툴바(`.ql-toolbar`)와 내용(`.ql-container`)을 세로로 배치할 수 있도록 `.custom-editor`를 flex 컨테이너로 만들고, direction을 column으로 설정했다.

내용이 툴바가 차지하고 남은 영역을 전부 차지할 수 있도록 `flex-grow: 1;` 속성을 설정했다.

라이브러리가 제공하는 `.ql-container`에 `height: 100%;`가 설정되어 있어서 에디터에 글을 작성할 때, 끝 부분에 도달하면 외부 컨테이너의 높이와 동일할 때까지 늘어나는 현상이 발생한다. 이를 방지하기 위해서 `.ql-container`에 `overflow-y: auto;` 속성을 설정한다. 끝 부분에 도달했을 때 외부 컨테이너의 높이와 동일할 때까지 늘어나는 대신, 내용 영역에 세로 스크롤이 생성된다. 즉, 에디터가 외부 컨테이너를 넘쳐흐르는 현상이 사라졌다.

```css
.custom-editor {
  --editor-border-color: rgb(226, 232, 240);
  --editor-border-radius: 0.375rem;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.custom-editor .ql-toolbar {
  font-family: inherit;
  border-color: var(--editor-border-color);
  border-top-left-radius: var(--editor-border-radius);
  border-top-right-radius: var(--editor-border-radius);
}

.custom-editor .ql-container {
  font-family: inherit;
  font-size: inherit;
  border-color: var(--editor-border-color);
  border-bottom-left-radius: var(--editor-border-radius);
  border-bottom-right-radius: var(--editor-border-radius);
  flex-grow: 1;
  overflow-y: auto;
}
```
