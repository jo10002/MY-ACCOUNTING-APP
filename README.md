<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Comptabilité WCI Djagblé</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<main>
<header>
 <div>
  <h1>Comptabilité WCI Djagblé</h1>
  <div class="sub">Chaque fonds est un compte. Montants en FCFA.</div>
 </div>
 <div class="btns">
  <button id="bAcc">Nouveau compte</button>
  <button id="bSave">Sauvegarde</button>
 </div>
</header>

<div class="panel" style="display:flex;flex-wrap:wrap;gap:24px">
 <div><div class="sub">Total disponible</div><div class="total" id="tAv"></div></div>
 <div><div class="sub">Total indisponible</div><div class="total" id="tUn" style="color:var(--warn)"></div></div>
</div>

<h2>Comptes</h2>
<div class="grid" id="accts"></div>

<div class="panel">
 <h2>Nouvelle opération</h2>
 <form id="f">
  <label>Type
   <select id="type"><option value="income">Entrée</option><option value="expense">Dépense</option><option value="transfer">Transfert</option></select>
  </label>
  <label><span id="lFrom">Compte</span><select id="from"></select></label>
  <label><span id="lFA">Disponibilité</span>
   <select id="fa"><option value="available">Disponible</option><option value="unavailable">Indisponible</option></select>
  </label>
  <label id="toW" hidden>Vers le compte<select id="to"></select></label>
  <label id="taW" hidden>Vers la disponibilité
   <select id="ta"><option value="available">Disponible</option><option value="unavailable">Indisponible</option></select>
  </label>
  <label>Montant<input id="amt" type="number" min="1" step="1" required inputmode="numeric"></label>
  <label>Date<input id="date" type="date" required></label>
  <label class="wide">Libellé<input id="desc" type="text" required></label>
  <label class="wide">Note (facultatif)<input id="note" type="text"></label>
  <div class="wide"><button class="p" type="submit">Enregistrer l’opération</button> <span class="msg" id="fm" role="status"></span></div>
 </form>
</div>

<h2 id="jt">Journal</h2>
<div class="panel tw"><table>
 <thead><tr><th>Date</th><th>Libellé</th><th>Compte</th><th>Type</th><th>Disponibilité</th><th class="n">Montant</th><th></th></tr></thead>
 <tbody id="rows"></tbody>
</table><div class="empty" id="none" hidden>Aucune opération pour ce compte.</div></div>
</main>

<dialog id="dA">
 <h2>Nouveau compte</h2>
 <form id="fA" style="grid-template-columns:1fr">
  <label>Nom du compte<input id="aName" required></label>
  <label>Description (facultatif)<input id="aDesc"></label>
  <div class="btns"><button class="p" type="submit">Créer le compte</button><button type="button" id="aX">Fermer</button></div>
 </form>
</dialog>

<dialog id="dS">
 <h2>Sauvegarde</h2>
 <p class="sub">Copiez ce texte pour garder une sauvegarde, ou collez ou chargez un fichier de sauvegarde puis choisissez « Importer ». L’import remplace les données actuelles.</p>
 <textarea id="json" spellcheck="false"></textarea>
 <div class="msg" id="sm" role="status"></div>
 <div class="btns">
  <button class="p" id="sCopy">Copier</button>
  <button id="sImp">Importer</button>
  <label style="display:inline-block"><input type="file" id="sFile" accept=".json,application/json"></label>
  <button id="sX">Fermer</button>
 </div>
</dialog>

<script src="script.js"></script>
</body>
</html>
