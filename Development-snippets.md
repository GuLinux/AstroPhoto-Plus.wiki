# Log changed properties on each rerender
```
        if(this.prevRenderedProps) {
            Object.keys(this.props).forEach(p => {
                if(this.props[p] !== this.prevRenderedProps[p]) {
                    console.log('property ', p, ' has changed');
                }   
            }); 
        }   
        this.prevRenderedProps = this.props;
```