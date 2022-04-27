## Styled System

프롭스로 기본적인 스타일을 줄 수 있다.

```tsx
import { Box, Text } from "@chakra-ui/react"

// m={2} refers to the value of `theme.space[2]`
<Box m={2}>Tomato</Box>

// You can also use custom values
<Box maxW="960px" mx="auto" />

// sets margin `8px` on all viewports and `12px` from the first breakpoint and up
<Box m={[2, 3]} />

// picks up a nested color value using dot notation
// => `theme.colors.gray[50]`
<Box color='gray.50' />

// raw CSS color value
<Box color='#f00' />

// background colors
<Box bg='tomato' />

// verbose prop
<Box backgroundColor='tomato' />

// adding linear gradient and color transitions
<Box w="100%" h="200px" bgGradient="linear(to-t, green.200, pink.500)" />

// adding radial gradient and color transitions
<Box w="100%" h="200px" bgGradient="radial(gray.300, yellow.400, pink.200)" />

// adding the text gradient
<Text
  bgGradient="linear(to-l, #7928CA, #FF0080)"
  bgClip="text"
  fontSize="6xl"
  fontWeight="extrabold"
>
  Welcome to Chakra UI
</Text>

{/* 기타 등등.. */}
```

`as` 프롭스로 실제 element 를 변경할 수 있다.

```tsx
<Button as='a' target='_blank' variant='outline' href='https://chakra-ui.com'>
  Hello
</Button>
``` 

Chakra UI 에서는 로컬 스토리지에 컬러 모드 상태를 저장한다. 컬러 모드를 body 클래스에 추가시켜 놓는다.

컬러모드와 같은 테마는 `extendTheme` 에 config 를 적절히 잘 만들어서 넘긴 다음, `ChakraProvider` 에 잘 넣어주면 된다. 

Chakra
I