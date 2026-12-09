# lasrespuestascatolicas-redirect

Proyecto de Vercel (equipo LosAreopagos) que atiende `lasrespuestascatolicas.com`
y `www`, y manda CUALQUIER ruta con 308 a
https://losareopagos.com/privacidad-respuestas-catolicas/ (ver `vercel.json`).

Se despliega con: `vercel deploy --prod --yes --scope los-areopagos`.
Los .html quedan como respaldo y no se suben (`.vercelignore`).

DNS en GoDaddy: A @ 216.150.1.1 y 216.150.16.1; CNAME www → vercel-dns.
`app.lasrespuestascatolicas.com` es otro repo (`lasrespuestascatolicas-web`, GitHub Pages): no tocar.
