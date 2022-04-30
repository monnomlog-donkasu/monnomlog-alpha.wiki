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

Chakra UI 에서는 각종 값을 CSS variables 로 변환한다. 폰트 크기, 색깔 등등..

Provider 의 cssVarsRoot 프롭스로 CSS variables 정의 위치를 변경시킬 수도 있다.

각종 props 로 넣는 토큰을 새롭게 만들 수도 있다. 아래 참조.

```tsx
import { ChakraProvider, extendTheme } from '@chakra-ui/react'
const customTheme = extendTheme({
  semanticTokens: {
    colors: {
      error: 'red.500',
      text: {
        default: 'gray.900',
        _dark: 'gray.50',
      },
    },
  },
})

const App = () => (
  <ChakraProvider theme={customTheme}>
    <Text color='text'>
      will be gray.900 in light mode and gray.50 in dark mode
    </Text>
  </ChakraProvider>
)
```

`Text` 컴포넌트에 `text` 값이 들어간 것을 주목하라. 이 `text` 는 어디서 왔을까? 바로 customTheme 의 semanticTokens 에서 왔다. `_dark`, `_light`, `_rtl`, `_ltr`, `_mediaReduceMotion`, `_hover`, `focus` 등을 이용할 수 있음.

브레이크포인트 관련

```tsx
const breakpoints = {
  sm: '30em',
  md: '48em',
  lg: '62em',
  xl: '80em',
  '2xl': '96em',
}

<Box bg='red.200' w={[300, 400, 500]}> {/* 각각 sm, md, lg이상 이런 순서로 적용됩니다! */}
  This is a box
</Box>
```

컬러 테마 만들기: Tools like Themera, Smart Swatch, Coolors or Palx are available to generate these palettes.

## 전략

전략을 어떻게 짤 것인가? 일단 느낀 점은 커스터마이징 할 수 있는 방법이 너무 다양해서, 목적에 따라 전략을 나눠야 할 필요성을 느낀다. 중구난방 코드가 될 가능성이 높음.

- 정말 기본 스타일은 `style.ts` 파일에 테마 커스터마이징 한다.
- 개별적으로 필요한 컴포넌트를 만들어 사용한다. (`lib/components/...`)


