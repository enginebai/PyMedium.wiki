 
## Text
* Plain text.
* Header1, header2.
* Bold, italic.
* Link.
* Quote.
* Separator.

#### Medium
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/text.png)

#### :point_right: Markdown:

```markdown
## Happy New Year 2017
Hi, this is for test post to check the `html element` . What’s going on?
If there is a good opportunity, I will grasp that. There is what I talk about, follow your heart. Make sure that you don’t waste your time.

### What will you focus in this new year?
Plain text, **Bold** , _Italic,_  [http://dual-cores.com.](https://medium.com/r/?url=http%3A%2F%2Fdual-cores.com.)  _This is a good starter._ 
> “If you’re interested, you come up with stories, excuses, reasons, and circumstances about why you can’t or why you won’t. If you’re committed, those go out the window. You just do whatever it takes.”
```

## List
* Ordered list
* Bulleted list

#### Medium:
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/list.png)

#### :point_right: Markdown:

```markdown
### Practice makes permanent

* Study something new hard by focusing intently, then take a break or at least change your focus to something different for a while.
* During the time of seeming relaxation, your brain’s diffuse mode has a chance to work away in the background and help you out with conceptual understanding.
* A little every day rather than all at once.


### How to form a chunk?

1. Focused attention.
2. Understanding the basic ideas or concepts.
3. Practice to help you gain mastery and a sense of the big-picture context.
```

## Image

#### Medium:
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/image.png)

#### :point_right: Markdown:

```markdown
![My article on Android Weekly](https://cdn-images-1.medium.com/max/800/1*E6lwGhadZh8w-7vkTEKZiw.png)
```

## Code block, inline code:
#### Medium:
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/code.png)

#### :point_right: Markdown: 

```markdown
### Code block
Inline Code `import com.dualcores.swagpoints.SwagPoints` to use this library.


@Override
public boolean onTouchEvent(MotionEvent event) {
   if (mEnabled) {
      // 阻止父View去攔截onTouchEvent()事件，確保touch事件可以正確傳遞到此層View。
      this.getParent().requestDisallowInterceptTouchEvent(true);

      switch (event.getAction()) {
         case MotionEvent.ACTION_DOWN:
            if (mOnSwagPointsChangeListener != null)
```

## Gist
#### Medium:
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/gist.png)

#### :point_right: Markdown:

```markdown
private double convertTouchEventPointToAngle(float xPos, float yPos) {
	// transform touch coordinate into component coordinate
	float x = xPos - mTranslateX;
	float y = yPos - mTranslateY;

	x = (mClockwise) ? x : -x;
	double angle = Math.toDegrees(Math.atan2(y, x) + (Math.PI / 2));
	angle = (angle &lt; 0) ? (angle + 360) : angle;
	return angle;
}

```

#### Embed link
* medium:
![](https://raw.githubusercontent.com/enginebai/m2m/master/art/link.png)

* :point_right: markdown:

```markdown
[enginebai/SwagPoints](https://github.com/enginebai/SwagPoints)

[How To Invest In Yourself.](https://medium.com/the-mission/how-to-invest-in-yourself-417fab1bc665)
```