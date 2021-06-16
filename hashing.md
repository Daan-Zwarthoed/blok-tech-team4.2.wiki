# Password hashing
**Author: Milan**

> #7 - Password hashing to secure your matching application.
> Password hashing transforms the text passwords into a string of fixed length using a hash function (similar to encryption). It is a common practice to store passwords as Hash Value in the database and not in Plain Text.

Omdat ik al tijdens mijn individuele stukje de feature profielen bekijken en aanmaken had gedaan, leek het mij logisch om voor het teamgedeelte login en registeren uit te werken. Natuurlijk willen we wachtwoorden niet in plaintekst opslaan. Daarom heb ik ook gekozen voor password hashing.

## Password hashing explained
Het hashen van wachtwoorden, is het principe om de string van een wachtwoord onleesbaar te maken. Deze nieuwe onleesbare string is opgebouwd met karakters die specifiek zijn ontworpen om het zo moeilijk mogelijk te maken om deze terug te converteren.

## Eigen implementatie
Password hashing gebeurd bij mij tijdens het registreren. Hierbij maak ik gebruik van de dependency [bcrypt](https://www.npmjs.com/package/bcrypt). We kunnen van alles hashen door middel van deze code te gebruiken:"

```Javascript
/**
 * @param {*} hashedVar = the variable that needs to be hashed
 * @param {*} saltRounds = an interger that determines how many times we'll randomize the string
 */
bcrypt.hash(hashedVar, saltRounds, (err, hash) => {
    // Store hash in your password DB.
});
```

### Salt
Voordat we ons variabel hashen, geven we een saltwaarde mee. Salt is een willekeurige string die de hash onvoorspelbaar maakt [_Selzer 2020_](https://heynode.com/blog/2020-04/salt-and-hash-passwords-bcrypt). De saltRounds is een waarde waarbij we een interger meegeven. Deze bepaald hoevaak we de salt toepassen aan de hash. Hoe hoger deze is, hoe sterker de hash.

### Database
Hieronder is een voorbeeld van hoe de database eruit zou kunnen zien met- en zonder hashen.

```Javascript
{
    // Zonder hash
    password: "password123"

    // Met hash
    password: "$2b$10$CKJzV4g1.AHdsC61Zs3RxupF2657hv973/p..4RB3TcmVPwjfQ6X2"
}
```

## Conclusie
Het hashen van betrouwbare gegevens is zeer belangrijk vanuit een privacy en security optiek. Het zorgt ervoor dat potetiele 'inbrekers' en andere ongewenste gebruikers niet toegang tot deze gegevens kunnen hebben.

### Bronnen
Selzer, M. (2020, 28 april). Salt and Hash Passwords with bcrypt. Heynode.Com. https://heynode.com/blog/2020-04/salt-and-hash-passwords-bcrypt
npm: bcrypt. (2021, 26 februari). Npm. https://www.npmjs.com/package/bcrypt