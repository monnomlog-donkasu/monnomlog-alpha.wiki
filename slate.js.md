## 이벤트 기반으로 어떤 slate 노드인지 알아내는 로직

```typescript
      event.preventDefault();
      const resultEntry = Editor.above<ElementNode>(editor, {
        at: ReactEditor.findEventRange(editor, event),
        match: (n) => Editor.isBlock(editor, n),
      });
      if (resultEntry) {
        // setContextMenuAnchorPoint({ x: event.clientX, y: event.clientY });
        // setContextMenuVisible(true);
        // setContextMenuPath(resultEntry[1]);
      }
```

## 다른 블록으로 전환

```tsx
<button
  type="button"
  onClick={() => {
    if (contextMenuPath) {
      Transforms.setNodes<ElementNode>(
        editor,
        {
          type: "CODE_BLOCK",
        },
        {
          at: contextMenuPath,
        }
      );
    }
  }}
>
  코드블록으로 전환
</button>
<button
  type="button"
  onClick={() => {
    if (contextMenuPath) {
      Transforms.setNodes<ElementNode>(
        editor,
        {
          type: "PARAGRAPH",
        },
        {
          at: contextMenuPath,
        }
      );
    }
  }}
>
  문단으로 전환
</button>
```

## 삽입하기

```tsx
export function insertSomeWords(editor: Editor) {
  Transforms.insertText(editor, "some words", {
    at: {
      anchor: { path: [0, 0], offset: 0 },
      focus: { path: [0, 0], offset: 3 },
    },
  });
}

export function insertSomeWords2(editor: Editor) {
  Transforms.insertText(editor, "some words", {
    at: {
      path: [0, 0],
      offset: 0,
    },
  });
}

```