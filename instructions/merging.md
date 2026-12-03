---
title: Merging
layout: base
header-image: "/assets/images/immigration_collage.jpg"
header-tier: banner
header-title: Merging
header-position: 35% center
---

{% include nav/instructions-tabs.html active="merging" %}

# How to send your essay to the class website

Your essay lives in your own copy of the project. The class website only shows it after your instructor adds it to the main project. To ask for that, you open a **pull request**. A pull request is just a message that says, "Here are my changes. Please add them."

Do this after you have finished editing and have committed your changes (see the **Editing your essay** tab).

Click any screenshot to see it larger. Click it again, press **Esc**, or use the **Close** button to come back.

## Step 1: Click Contribute

1. Go to your copy of the project on GitHub (the page with your name at the top and "forked from" under the title).
2. Find the box that says your branch is "commits ahead" of the main project.
3. Click the **Contribute** button.

![The GitHub repository page with the Contribute button circled]({{ '/assets/images/instructions/merge.png' | relative_url }}){: class="zoomable"}

## Step 2: Click Open pull request

1. A small box opens under the Contribute button.
2. Click the green **Open pull request** button.

![The Contribute menu with the green Open pull request button circled]({{ '/assets/images/instructions/merge-2.png' | relative_url }}){: class="zoomable"}

## Step 3: Add a title

1. You are now on a page called "Comparing changes." You do not need to change anything at the top.
2. Click the box under **Add a title**.
3. Type a short title, like "Added my essay". Put your name in it so your instructor knows whose it is, like "Added my essay - Maria Lopez".

You can leave the description box empty.

![The Add a title box with a short title typed in and circled]({{ '/assets/images/instructions/merge-add-title.png' | relative_url }}){: class="zoomable"}

## Step 4: Click Create pull request

1. Scroll down to the bottom of the page.
2. Click the green **Create pull request** button.

![The green Create pull request button circled at the bottom of the page]({{ '/assets/images/instructions/merge-3.png' | relative_url }}){: class="zoomable"}

That's it. Your pull request is sent. Your instructor will look it over and add it to the class website. You do not need to do anything else, but you can come back to this page to see if there are comments.

## If something goes wrong

- **I don't see the Contribute button.** Make sure you are on your own copy of the project, not the class one, and that you committed your changes.
- **It says "No changes" or "Nothing to compare."** Your changes may not be committed yet. Go back to the **Editing your essay** tab and finish the Save step.
- Still stuck? Ask your instructor and tell them which step you were on.

<style>
img.zoomable { display:block; width:auto; height:auto; max-width:min(100%,760px); max-height:70vh; border:1px solid #ccc; cursor:zoom-in; }
#zoom-overlay { position:fixed; inset:0; background:rgba(0,0,0,.85); z-index:10000; display:none; align-items:center; justify-content:center; cursor:zoom-out; }
#zoom-overlay.open { display:flex; }
#zoom-overlay img { max-width:96vw; max-height:88vh; background:#fff; }
#zoom-close { position:absolute; top:12px; right:16px; padding:.5rem 1rem; font-size:1rem; cursor:pointer; }
</style>
<div id="zoom-overlay" role="dialog" aria-label="Enlarged screenshot"><button id="zoom-close" type="button">Close &times;</button><img id="zoom-img" src="" alt=""></div>
<script>
(function () {
  var overlay = document.getElementById('zoom-overlay');
  var big = document.getElementById('zoom-img');
  function close() { overlay.classList.remove('open'); big.src = ''; }
  document.querySelectorAll('img.zoomable').forEach(function (img) {
    img.addEventListener('click', function () {
      big.src = img.src;
      big.alt = img.alt;
      overlay.classList.add('open');
    });
  });
  overlay.addEventListener('click', close);
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') close(); });
})();
</script>
