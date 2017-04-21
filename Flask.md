Back-End Using Flask:

We used flask for back-end.
Templates and static files are stored in subdirectories within the application’s Python source tree, with the names templates and static respectively.We had to put all our HTML files into the templates folder and the CSS, JS, images into the static folder.
Installation: Type pip install Flask into the terminal.
Here is how we implemented Flask:
1. First we imported the flask class. [import Flask]
2. Next we created an instance of this class. The first argument is the name of the application’s module or package. [app=Flask(__name__) ]. This is needed so that Flask knows where to look for templates, static files, and so on. We then used the route() decorator to tell Flask what URL should trigger our function.
3.The function is given a name which is also used to generate URLs for that particular function, and returns the message we want to display in the user’s browser. The route() decorator is used to bind a function to a URL. For example: 
@app.route('/apple')
def apple():
        return render_template('apple.html')

4. Then we had to modify our html files replacing the href's value from a relative address to  a href="{{ url_for('apple') }}".
5. Lastly, we had to run app.py and go to the website locally to test if it works.



