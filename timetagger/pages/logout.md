# Logout

<script src='./app/tools.js'></script>

<script>

async function logout() {
    await tools.logout();

    let state = tools.url2dict(location.hash);
    let page = new URL(state.page || "./", location.href);
    if (page.origin !== location.origin) { page = new URL("./", location.href); }
    location.replace(page.href);
}

window.addEventListener('load', logout);
</script>

Logging out ...
