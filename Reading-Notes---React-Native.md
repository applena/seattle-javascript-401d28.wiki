# Getting Started
https://facebook.github.io/react-native/docs/getting-started

1. `npm install expo-cli`
2. `expo init AwesomeProject`
3. cd into AwesomeProject
4. `npm start`

# Learn the Basics
https://facebook.github.io/react-native/docs/tutorial

* uses native components instead of web components as building blocks
## Props
* Text, Image, View components

## State
* set state in constructor and setState when you want to change it
* works the same as in React

## Style
* style app using JS
* components accept a prop name of 'style' -> just like css but camel case
* use StyleSheet.create to define several styles in one place
```
const styles = StyleSheet.create({
  bigBlue: {
    color: 'blue',
    fontWeight: 'bold',
    fontSize: 30,
  },
  red: {
    color: 'red',
  },
});

export default class LotsOfStyles extends Component {
  render() {
    return (
      <View>
```

## Height and Width
* dimensions are unitless and represent pixels
```
<View>
        <View style={{width: 50, height: 50, backgroundColor: 'powderblue'}} />
        <View style={{width: 100, height: 100, backgroundColor: 'skyblue'}} />
        <View style={{width: 150, height: 150, backgroundColor: 'steelblue'}} />
      </View>
```

## Flex Dimensions
* use Flex in a style to have the component expand and shrink dynamically based on available space
* flex: 1 => fill all available space evenly
* flex: 2 => take twice as much as space as your siblings
```
      <View style={{flex: 1}}>
        <View style={{flex: 1, backgroundColor: 'powderblue'}} />
        <View style={{flex: 2, backgroundColor: 'skyblue'}} />
        <View style={{flex: 3, backgroundColor: 'steelblue'}} />
      </View>
```
## layouts with flexbox
* works the same on CSS as React Native EXCEPT:
1. flexDirection defaults to column
2. flex parameter only supports a single number
```
      <View style={{flex: 1, flexDirection: 'row'}}>
        <View style={{width: 50, height: 50, backgroundColor: 'powderblue'}} />
        <View style={{width: 50, height: 50, backgroundColor: 'skyblue'}} />
        <View style={{width: 50, height: 50, backgroundColor: 'steelblue'}} />
      </View>
```
### justify contnet
* determines the distribution of the children along the primary axis
- flex-start, center, flex-end, space-around, space-between, space-evenly
```
      <View style={{
        flex: 1,
        flexDirection: 'column',
        justifyContent: 'space-between',
      }}>
        <View style={{width: 50, height: 50, backgroundColor: 'powderblue'}} />
        <View style={{width: 50, height: 50, backgroundColor: 'skyblue'}} />
        <View style={{width: 50, height: 50, backgroundColor: 'steelblue'}} />
      </View>
```
### Align items
* determines the alignment of children along the secondary axis (if primary = row, secondary = column)
- flex-start, center, flex-end, stretch

## Handling Text Input
* TextInput = allows users to enter text
* onChangeText = props that takes a function when text changes
* onSubmitEditing = prop that takes a function and called when text is submitted
```
  render() {
    return (
      <View style={{padding: 10}}>
        <TextInput
          style={{height: 40}}
          placeholder="Type here to translate!"
          onChangeText={(text) => this.setState({text})}
        />
        <Text style={{padding: 10, fontSize: 42}}>
          {this.state.text.split(' ').map((word) => word && '🍕').join(' ')}
        </Text>
      </View>
    );
  }
}
```

## Handling Touches
* React Native has components to handle common gestures

### Displaying a Basic Button
```
<Button
  onPress={() => {
    Alert.alert('You tapped the button!');
  }}
  title="Press Me"
/>
```
```
export default class ButtonBasics extends Component {
  _onPressButton() {
    Alert.alert('You tapped the button!')
  }

  render() {
    return (
      <View style={styles.container}>
        <View style={styles.buttonContainer}>
          <Button
            onPress={this._onPressButton}
            title="Press Me"
          />
        </View>
        <View style={styles.buttonContainer}>
          <Button
            onPress={this._onPressButton}
            title="Press Me"
            color="#841584"
          />
        </View>
        <View style={styles.alternativeLayoutButtonContainer}>
          <Button
            onPress={this._onPressButton}
            title="This looks great!"
          />
          <Button
            onPress={this._onPressButton}
            title="OK!"
            color="#841584"
          />
        </View>
      </View>
```
## Touchables
* touchable components provide the ability to capture tapping gestures
* TouchableHighlight = anywhere you would use a button or link - view's background will be darkened when pressed
* TouchableNativeFeedback = android only - inky surface that ripples
* TouchableOpacity = reduces the opacity of the button
* TouchableWithoutFeedback = handles touch without feedback
