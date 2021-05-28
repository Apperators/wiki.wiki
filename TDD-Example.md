## Reusable Tab Component in React, TypeScript
Suppose that we want to create a tab component that can be used in a navigation panel. We want to make it reusable since we will have multiple navigation tabs.  

1. Create a folder in which to store the component-related files. We'll call our folder ReusableTab.
2. Create a test file in the ReusableTab folder called ReusableTab.test.tsx
3. Test file setup. You will need the following:
    - renderedComponent - This is a top level variable that will be assigned to the component you are testing in the beforeEach().
    - testProps - An object containing the props you expect the component will need. It should be typed using the prop interface that will be created in the component later. Include mock data if necessary. Functions can typically be mocked using jest.fn().
    - beforeEach() - Set renderedComponent to the component you need to test using mount(). This is also where you should set API mocks (see example further down) and reset any data in the testProps that is not reset by jest in the afterEach(). Any mocks, spies, or props that are set in the beforeEach should come before the `renderedComponent = mount(...)` line.
    - afterEach() - Unmount the renderedComponent and reset jest mocks.  

```
import React from 'react';
import { ReactWrapper, mount } from 'enzyme';

let renderedComponent: ReactWrapper;

const testProps: ReusableTabProps = {
  label: 'Mock Label'
}

beforeEach(() => {
  renderedComponent = mount(<ReusableTab {...testProps} />);
});

afterEach(() => {
  renderedComponent.unmount();
});

```

Note that the the test file won't even compile at this point because the ReusableTab component and the ReusableTabProps interface do not exist. When setting up a test file for the first time, we need to make sure it compiles even before moving on to the first stage of TDD.

4. **Make it compile:** Create a ReusableTab.tsx file in the ReusableTab folder and add the initial setup: just enough to allow the code and test to compile.

```
import React, { FunctionComponent } from 'react';

export interface ReusableTabProps {
  label: string;
}

const ReusableTab: FunctionComponent<ReusableTabProps> = (props) => {
  return (
    <div></div>
  );
};

export default ReusableTab;
```

Import the component and interface into the test file to resolve compiler errors.

```
import React from 'react';
import { ReactWrapper, mount } from 'enzyme';
import ReusableTab, { ReusableTabProps } from './ReusableTab';

let renderedComponent: ReactWrapper;

const testProps: ReusableTabProps = {
  label: 'Mock Label'
}

beforeEach(() => {
  renderedComponent = mount(<ReusableTab {...testProps} />);
});

afterEach(() => {
  renderedComponent.unmount();
});

```

5. **Red:** Create a describe block and the first test. The first test does not need to be (nor should it be) extensive. It could be as simple as expecting a string of text to be rendered. **Make sure the test actually fails. False positives are dangerous,** so if it passes, do not move on to writing production code.

```
import React from 'react';
import { ReactWrapper, mount } from 'enzyme';
import ReusableTab, { ReusableTabProps } from './ReusableTab';

let renderedComponent: ReactWrapper;

const testProps: ReusableTabProps = {
  label: 'Mock Label'
}

beforeEach(() => {
  renderedComponent = mount(<SideNavFlyoutTab {...testProps} />);
});

afterEach(() => {
  renderedComponent.unmount();
});

describe('<SideNavFlyoutTab />', () => {
  it('should render', () => {
    expect(renderedComponent).toBeDefined();
    expect(renderedComponent.text()).toBe(testProps.label);
  });
});

```

We now have a failing test and have completed the Red step of TDD. We may now allow ourselves to move to the second step: Green. Only write enough production code to make the current failing test pass.

6. **Green:** Make the test pass with the minimal amount of code. We could make the test pass by returning any container with the label text (e.g. `<div>{props.label}</div>`), but we have the foresight to know that this is going to be a button. So it is ok and reasonable to return a button now.

```
import React, { FunctionComponent } from 'react';

export interface ReusableTabProps {
  label: string;
}

const ReusableTab: FunctionComponent<ReusableTabProps> = (props) => {
  return (
    <button>{props.label}</button>
  );
};

export default ReusableTab;
```

We have now completed the Green step in the cycle of TDD. Moving on to Refactor.

7. **Refactor:** Check for code that needs refactoring. This example is so small and clean that there isn't really anything to refactor at this point. This is a good point to add some styling though, so let's use className and [tailwindcss](https://tailwindcss.com/) to improve the UI.
```
<button
  className="focus:outline-none pl-3 pr-2 pt-2 pb-3 text-lg hover:bg-astroTert-400 hover:shadow-xl"
>
  {props.label}
</button>
```

8. **Red:** Write another failing test. We want our button to do something when it is clicked, so let's write a test for that. Don't forget to add any new props needed for this test to testProps.

```
...

const testProps: ReusableTabProps = {
  label: 'Mock Label',
  handleClick: jest.fn()
}

...

describe('<SideNavFlyoutTab />', () => {
  it('should render', () => {
    expect(renderedComponent).toBeDefined();
  });

  it('should call handleClick() when button is clicked', () => {
    await act(async () => {
      renderedComponent.find('#reusableTabBtn').simulate('click');
    });
    renderedComponent.update();
    expect(testProps.handleClick).toHaveBeenCalled();
  });
});
```

9. **Green:** Add handleClick to the prop interface and id and onClick to the button.

```
...

export interface ReusableTabProps {
  label: string;
  handleClick: () => void;
}

...

<button
  id="reusableTabBtn"
  className="focus:outline-none pl-3 pr-2 pt-2 pb-3 text-lg hover:bg-astroTert-400 hover:shadow-xl"
  onClick={() => props.handleClick()}
>
  {props.label}
</button>
```

10. **Refactor:** Again, this is a relatively small example and there is no obvious need to refactor.