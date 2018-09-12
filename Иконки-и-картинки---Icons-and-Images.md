Иконки добавляются в директорию 'icons' текущего модуля (например, src/client/modules/common/icons). На данный момент иконки могут быть только в формате svg. Название иконки должно заканчиваться на Icon и быть в PascalCase (например, CameraIcon.svg).

Иконки ведут себя как обычные компоненты реакта:
```javascript
import CameraIcon from '../../common/icons/CameraIcon'; // Дефолтный импорт, разрешен только для иконок и картинок!
import CrossIcon from '../../common/icons/CrossIcon';

...

// Размеры, цвет и прочие параметры задаются через props
// props типизированы: React.SVGProps<SVGSVGElement>
<CameraIcon width="16" height="16" fill="red" />
<CrossIcon width="16" height="16" fill="blue" />
```
Для иконок не нужно ничего генерировать самостоятельно.

Картинки добавляются в директорию 'images' текущего модуля. На данный момент картинки могут быть только в формате jpg и png. Название картинки должно заканчиваться на Image и быть в camelCase.

Картинки являются путями до них:
```javascript
import styled from 'styled-components';
import testImage from '../../common/images/testImage'; // Дефолтный импорт, разрешен только для иконок и картинок!

const Test = styled.div`
    background-image: url("${testImage}"); // webpack заресолвит путь до картинки!
`;
```
Для картинок ничего не нужно генерировать самостоятельно.

Картинки и иконки, которые используются только в одном компоненте, можно добавлять в директорию этого компонента. Картинки и иконки можно группировать в директории.