``How to add to site:

create HTML file and save it,

add link property href to https://raw.githubusercontent.com/Miskoking800/S-Video-Player/main/s_v_player_style.css,

and script src to https://raw.githubusercontent.com/Miskoking800/S-Video-Player/main/s_v_player_style.js,


add this code:


<figure>

        <video id="video" src="yourvideourl" autoplay="true"></video>
        <div class="content">
            <figcaption>
                <label id="timer" for="progress" role="timer"></label>
                <button id="play" aria-label="Play" role="button">►</button>
                <progress id="progress" max="100" value="0">Progress</progress>
                </figcaotion>
            
              </div>
             
      </figure>



-----------------------------------------------------------------------------------------

open your file where you want to insert video,
paste this code:


<iframe id="iframe" width="1042" height="586" src="yourfilename" title="Shark video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


---------------------------------
Enjoy !

---------------------------------
If you want to add fullscreen add to your file where you want to insert video button with attribute:

onclick="openFullscreen()"


