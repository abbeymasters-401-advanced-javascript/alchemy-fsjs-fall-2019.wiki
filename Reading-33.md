## How to Build Your Own Hook

Building our own hooks lets us extract component logic to be re-used as other functions. Hooks are really just functions, so anything that we want to use multiple times can be a nice, functional hook!
> A custom Hook is a JavaScript function whose name starts with ”use” and that may call other Hooks.

The first word of the function should be use so that we know the rules of Hooks apply to it. 
We can use custom hooks for uses like form handling, animation, declarative subscriptions, timers, and more.

> useEffect tells React that our component needs to do something after the component renders. It runs after the first render and after every update.

Example: 
export default function AllCharacters() {

  const [characters, setCharacters] = useState([]);


  useEffect(() => {

    const URL = 'https://rickandmortyapi.com/api/character';

    getCharacters(URL)

      .then(newCharacters => setCharacters(newCharacters.results));

  });


  return (

    <div>

      <Characters characters={characters} />

    </div>

  );
}