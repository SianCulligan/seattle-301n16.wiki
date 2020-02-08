# EJS Partials

Partials come in handy when you want to reuse the same HTML across multiple views. Partials are basically just views that are designed to be used from within other views. They are particularly useful for reusing the same markup between different views, layouts, and even other partials 

To create: 
* Under the **views/partials/ directory** create a file called **navbar.ejs** which will contain only the HTML for the navigation bar at the top of the home and post pages

`<!-- views/partials/navbar.ejs -->
    <div class="header clearfix">
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>`

* To create the footer create a footer.ejs in the same directory

`<!-- views/partials/footer.ejs -->
    <footer class="footer">
        <p>© 90210 Lawyer Stuff.</p>
    </footer>`

* Including a partial in EJS is quite straightforward. You use <%- include( PARTIAL_FILE ) %> where the partial file is relative to the template you use it in.