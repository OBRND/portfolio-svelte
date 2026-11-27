<!-- Decorative objects share the devices' perspective and material palette. -->
<div class="desk" aria-hidden="true">
	<div class="board">
		{#each ['near', 'far'] as end}
			<div class="sled {end}">
				<div class="rail-face"></div>
				<div class="rail-face inner"></div>
				<div class="foot-rail"></div>
			</div>
		{/each}
		<div class="surface">
			<div class="desk-mat"></div>
			<div class="notebook">
				<div class="pages"></div>
				<div class="page-edge fore"></div>
				<div class="page-edge foot"></div>
				<div class="page-edge head"></div>
				<div class="spine"></div>
				<div class="cover">
					<span class="book-label">FIELD NOTES<span>Ideas / build / repeat</span></span>
					<span class="book-mark">&lt;/&gt;</span>
				</div>
				<span class="elastic"></span>
				<span class="bookmark"></span>
			</div>
			<div class="pen">
				{#each { length: 8 } as _, i}
					<div class="barrel" style="--angle: {i * 45}deg; --light: {49 + 37 * Math.cos((i + 1) * Math.PI / 4)}%">
						<div class="nib"></div>
					</div>
				{/each}
				<div class="pen-cap"></div>
				<div class="clip"></div>
			</div>
			<div class="coffee">
				<div class="coaster"></div>
				{#each { length: 24 } as _, i}
					<div class="cup-side" style="--turn: {i * 15}deg; --cup-light: {65 + Math.cos(i * Math.PI / 12) * 30}%"></div>
				{/each}
				<div class="cup-handle"></div>
				<div class="cup-top"></div>
			</div>
		</div>
		<div class="board-edge front"></div>
		<div class="board-edge left"></div>
		<div class="board-edge right"></div>
	</div>
</div>

<style>
	.desk {
		--board-depth: calc(var(--H) * 1.95);
		--board-thick: calc(var(--u) * 2.2);
		position: absolute;
		left: calc(50% - var(--W) * 1.3);
		top: calc(50% + var(--H) / 2 + var(--bezel) + var(--u) * 1.5 + 3px);
		width: calc(var(--W) * 2.25);
		height: var(--board-depth);
		transform: translateZ(calc(var(--H) * -0.16)) rotateX(90deg);
		transform-origin: 50% 0;
		transform-style: preserve-3d;
		pointer-events: none;
	}

	.board {
		position: absolute;
		inset: 0;
		transform-style: preserve-3d;
	}

	/* A folded steel frame at each end, mounted into the underside. */
	.sled {
		--tube: calc(var(--W) * 0.033);
		position: absolute;
		left: 8%;
		top: 12%;
		width: calc(var(--board-depth) * 0.76);
		height: calc(var(--W) * 0.62);
		transform-origin: 0 0;
		transform: translateZ(calc(0px - var(--board-thick))) rotateZ(90deg) rotateX(-90deg);
		transform-style: preserve-3d;
	}

	.sled.far {
		left: 90%;
	}

	.rail-face {
		position: absolute;
		inset: 0;
		border: var(--tube) solid #353c3f;
		border-bottom-color: #40474a;
	}

	.rail-face.inner {
		transform: translateZ(calc(0px - var(--tube)));
		border-color: #282e31;
	}

	.sled::before, .sled::after {
		content: '';
		position: absolute;
		top: 0;
		bottom: 0;
		width: var(--tube);
		transform-origin: left;
		transform: rotateY(90deg);
		background: linear-gradient(#272d30, #51595c 24%, #454c4e);
	}

	.sled::after {
		left: 100%;
	}

	.foot-rail {
		position: absolute;
		inset: auto 0 0;
		height: var(--tube);
		transform-origin: top;
		transform: rotateX(-90deg);
		background: #646b6d;
	}

	.surface {
		position: absolute;
		inset: 0;

		background:
			linear-gradient(115deg, #ffffff0c, transparent 45%, #00000026),
			repeating-linear-gradient(2deg, #b08a5c0b 0 1px, transparent 1px 7px),
			linear-gradient(100deg, #5c4939, #77604a 46%, #4b3c31);
		box-shadow:
			inset 0 0 0 2px #d5b38c35,
			0 0 calc(var(--u) * 5) #00000030,
			0 calc(var(--u) * 4) calc(var(--u) * 9) #00000040;
		transform-style: preserve-3d;
	}

	.board-edge {
		position: absolute;
		background: linear-gradient(#6a503b, #382b23);
		border-bottom: 2px solid #231d19;
	}

	.front {
		left: 0;
		top: 100%;
		width: 100%;
		height: var(--board-thick);
		transform-origin: 50% 0;
		transform: rotateX(-90deg);

	}

	.left,
	.right {
		top: 0;
		width: var(--board-thick);
		height: 100%;
	}

	.left {
		right: 100%;
		transform-origin: 100% 50%;
		transform: rotateY(-90deg);
	}

	.right {
		left: 100%;
		transform-origin: 0 50%;
		transform: rotateY(90deg);
	}

	.desk-mat {
		position: absolute;
		inset: 9% 3% 22% 30%;
		border-radius: calc(var(--u) * 2);
		border: 2px solid #ffffff13;
		background: linear-gradient(120deg, #303534, #202524);
		box-shadow: 0 4px 5px #00000030, inset 0 0 0 6px #00000015;
	}

	.notebook {
		position: absolute;
		--paper: calc(var(--u) * 1.1);
		left: 82.5%;
		top: 42%;
		width: 12%;
		height: 34%;
		transform: translateZ(1px) rotateZ(-2deg);
		transform-style: preserve-3d;
	}

	.pages,
	.cover {
		position: absolute;
		inset: 0;
		border-radius: 1px;
	}

	.pages {
		inset: 0;
		background: #263e34;
		box-shadow: 4px 7px 9px #0006;
	}

	.page-edge {
		position: absolute;
		background: repeating-linear-gradient(to bottom, #e3dac7 0 2px, #b6ad98 2px 3px);
	}

	.foot,
	.head {
		top: 100%;
		width: 100%;
		height: var(--paper);
		transform-origin: top;
		transform: rotateX(90deg);
	}

	.head {
		top: 0;
	}

	.spine {
		position: absolute;
		height: 100%;
		width: var(--paper);
		background: #263e34;
		transform-origin: left;
		transform: rotateY(-90deg);
	}

	.fore {
		left: 100%;
		height: 100%;
		width: var(--paper);
		transform-origin: left;
		transform: rotateY(-90deg);
		background: repeating-linear-gradient(to right, #e3dac7 0 2px, #b6ad98 2px 3px);
	}

	.cover, .bookmark {
		transform: translateZ(var(--paper));
	}

	.elastic {
		transform: translateZ(calc(var(--paper) + 1px));
	}

	.cover {
		padding: 12% 12% 12% 16%;
		border: 1px solid #9daf8f55;
		background: linear-gradient(100deg, #233e34 4%, #49634e 5%, #344e40 8%, #405a48);
		box-shadow: inset -2px 2px 2px #ffffff12;
		color: #c4c4a3;
	}

	.book-label {
		display: grid;
		gap: calc(var(--u) * 0.65);
		font: 500 calc(var(--u) * 1.35) / 1.2 var(--font-mono);
		letter-spacing: 0.12em;
	}

	.book-label span {
		font-size: 0.5em;
		letter-spacing: 0.04em;
	}

	.book-mark {
		position: absolute;
		bottom: 14%;
		font: calc(var(--u) * 2.5) / 1 var(--font-mono);
		opacity: 0.7;
	}

	.elastic {
		position: absolute;
		inset: 0 13% 0 auto;
		width: 3.5%;
		background: #1c3029;
		box-shadow: 2px 0 2px #00000035;
	}

	.bookmark {
		position: absolute;
		top: 100%;
		left: 19%;
		width: 4%;
		height: 9%;
		background: #d89562;
	}

	.pen {
		--radius: calc(var(--u) * 0.63);
		position: absolute;
		left: 95%;
		top: 47%;
		width: calc(var(--radius) * 2);
		height: 24%;
		transform: rotateZ(-2deg) translateZ(var(--radius));
		transform-style: preserve-3d;
	}

	.barrel {
		position: absolute;
		left: 29%;
		width: 42%;
		height: 100%;
		transform: rotateY(var(--angle)) translateZ(var(--radius));
		transform-style: preserve-3d;
		background: linear-gradient(to bottom, #bdb7a9 0 3%, transparent 3% 68%, #b6a17c 68% 71%, transparent 71%),
			color-mix(in srgb, #626d73 var(--light), #14191d);
	}

	.nib {
		position: absolute;
		top: 100%;
		width: 100%;
		height: calc(var(--radius) * 3.86);
		transform-origin: top;
		transform: rotateX(-15deg);
		clip-path: polygon(0 0, 100% 0, 50% 100%);
		background: color-mix(in srgb, #e3dfd5 var(--light), #565958);
	}

	.pen-cap {
		position: absolute;
		width: 108%;
		aspect-ratio: 1;
		top: 0;
		left: -4%;
		border-radius: 50%;
		background: #aaa99f;
		transform: translateY(-50%) rotateX(90deg);
	}

	.clip {
		position: absolute;
		inset: 4% 30% 62%;
		border-radius: 2px 2px 50% 50%;
		background: linear-gradient(90deg, #696d6a, #f0eee3 54%, #9b9e97);
		transform: translateZ(calc(var(--radius) * 1.32));
	}

	.coffee {
		--cup: calc(var(--u) * 13);
		--cup-h: calc(var(--u) * 12);
		position: absolute;
		left: 15%;
		top: 7%;
		width: var(--cup);
		height: var(--cup);
		transform-style: preserve-3d;
	}

	.coaster {
		position: absolute;
		inset: -15%;
		border-radius: 50%;
		background: #ac855d;
		box-shadow: 0 4px #6c5038, 8px 10px 12px #00000040;
	}

	.cup-side {
		position: absolute;
		left: calc(50% - var(--cup) * 0.067);
		top: 50%;
		width: calc(var(--cup) * 0.134);
		height: var(--cup-h);
		transform-origin: 50% 0;
		transform: rotateZ(var(--turn)) translateY(calc(var(--cup) * -0.5)) rotateX(90deg);
		background: color-mix(in srgb, #e6e2d4 var(--cup-light), #777e76);
	}

	.cup-top {
		position: absolute;
		inset: 0;
		border-radius: 50%;
		border: calc(var(--u) * 0.9) solid #e6e2d4;
		background: radial-gradient(ellipse at 45% 40%, #5a3825, #352117 70%);
		box-shadow: inset 0 0 0 3px #a99d84, inset 4px 7px 10px #160d0a;
		transform: translateZ(var(--cup-h));
	}

	.cup-handle {
		position: absolute;
		left: 90%;
		top: 50%;
		width: 45%;
		height: calc(var(--cup-h) * 0.65);
		border: calc(var(--u) * 1.1) solid #c6c8bb;
		border-radius: 30% 55% 55% 30%;
		transform-origin: 50% 0;
		transform: translateZ(calc(var(--cup-h) * 0.2)) rotateX(90deg);
	}

	:global(.showcase.compact) .desk {
		left: calc(50% - var(--W) * 0.98);
		width: calc(var(--W) * 1.85);
	}

	:global(.showcase.compact) .coffee {
		left: 85%;
		top: 7%;
	}

	:global(.showcase.compact) .desk-mat {
		inset: 9% 24% 29% 25%;
	}

	:global(.showcase.compact) .notebook {
		left: 75%;
		width: 16%;
		top: 64%;
		height: 27%;
	}

	:global(.showcase.compact) .pen {
		left: 94%;
		top: 68%;
		height: 19%;
	}
</style>
