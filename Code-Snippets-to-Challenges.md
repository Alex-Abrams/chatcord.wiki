Problem:  I needed line breaks for when a comment's string was to large and would extend off the page. 

Solution: Take the comment (comment.body) string and split it up into separate strings within an array.  Each string would be length 170 which would be the appropriate line size for this app.  The array would then be looped over inside my render() function and displayed together. 

     const lineStarter = (comment) => {
      let lines = comment.length / 170;  //determine how many segments of 170
      let round = Math.floor(lines);
      let segments = (lines % 1 === 0) ? round : round + 1;
      let lineArray = [];
      let copyComment = comment;
      let position = 0;

      for (let i = 0; i < segments; i++) {
        let chunk = copyComment.slice(position, position + 170);
        lineArray.push(chunk);
        position += chunk.length;
      };

      return lineArray;
    }

    const correctedCommentLines = lineStarter(comment.body);  //comment.body === comment object's user input string


An example of correctedCommentLines --> ["Hello my name is...", "I sure do love fridays and..."]

Inside my return function:

          <ul id="comment-line">
            {correctedCommentLines.map((line, index) => <li key={index}>{line}</li> )}
          </ul>


***

Problem: Many of the app's containers did not variably fill the screen when viewed in screens of different sizes (i.e. my laptop 1920x1080 vs my monitor's 3840x2160).

Solution: Use React and the local state to change the class Name of the variable containers depending on the screen size.  Use two CSS .classNames to target small screens or large screens/

My constructor: 

        this.state = {
          smallScreen: false,
         };

Using lifecycle methods to detect a screen change:

    componentDidMount() {
      if (window.innerWidth < 1800) {
        this.setState({ smallScreen: !this.state.smallScreen });
      };
    }

Within my render method, a variable dependent boolean to set the container's className:

    const screenSize = (this.state.smallScreen) ? 'mainSmall' : 'main';

I then set the appropriate height and width in my CSS pages that would change depending if the className was 'mainSmall' or 'main'.
