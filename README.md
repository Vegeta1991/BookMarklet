let term = window.getSelection().toString();

if (!term) {
    term = prompt("Please enter a search term:");
}

if (term) {
    let height = window.innerHeight - 2;
    let topHeight = window.screen.availHeight - window.innerHeight;

    let leftWidth;
    let width;

    if (window.innerHeight < 800) {
        leftWidth = window.innerHeight - 294;
        width = 240;
    } else if (window.innerHeight < 1024) {
        leftWidth = window.innerHeight - 325;
        width = 320;
    } else {
        leftWidth = window.innerHeight - 408;
        width = 400;
    }

    window.open(
        "https://www.google.com/search?q=" + encodeURIComponent(term),
        "_blank",
        "height=" + height +
        ",width=" + width +
        ",left=" + leftWidth +
        ",top=" + topHeight
    );
}
