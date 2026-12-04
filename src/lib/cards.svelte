<script>
	export let caracter;
</script>

<div class="subcard">
	<img src={caracter.image} alt={caracter.name} />
	<h2>{caracter.name}</h2>
	<h3>{caracter.species}</h3>
	<h3>{caracter.status}</h3>
</div>

<style>
	.subcard {
		background-color: rgb(221, 217, 217);
		text-align: center;
		border-radius: 10px;
		border: 1px solid black;
		padding: 10px;
	}
	.subcard img {
		border-radius: 10px 10px 0 0;
		width: 100%;
	}
</style>
