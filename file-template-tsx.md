```typescript
import * as React from 'react';
import injectSheet from 'react-jss';
import { Theme } from '../../theme/types';

export interface Classes {
  container: string,
}

export interface Props {
  classes?: Classes,
}

const styles = (theme: Theme) => ({
});

@injectSheet(styles)
export default class ${NAME} extends React.PureComponent<Props, {}> {
  render() {
    // const { } = this.props;

    return (
      <div className={classes!.container}>
        
      </div>
    );
  }
}
```