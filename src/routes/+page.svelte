<script lang="ts">
    import { assets } from "$app/paths";
    import { Button } from "$lib/components/ui/button/index.js";
    import icon from "$lib/assets/icon.png";
    import appstore from "$lib/assets/appstore.svg";
    import playstore from "$lib/assets/playstore.svg";
    import image2 from "$lib/assets/image2.png";
</script>

<div
    class="min-h-screen bg-gradient-to-br from-indigo-50 via-white to-purple-50"
>
    <!--Nav-->
    <nav class="w-full container mx-auto px-6 py-8">
        <div class="w-full flex items-center justify-between">
            <a
                href="/"
                class="flex items-center text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 to-purple-600 no-underline hover:no-underline font-bold text-2xl lg:text-3xl transition-all duration-300 hover:scale-105"
            >
                <img
                    src={icon}
                    alt="Hooplab Logo"
                    class="h-10 w-10 mr-3 rounded-xl shadow-md"
                />
                Hooplab
            </a>
        </div>
    </nav>

    <!--Main-->
    <div class="container pt-12 md:pt-24 px-6 mx-auto max-w-7xl">
        <div class="flex flex-col md:flex-row items-center gap-12">
            <!--Left Col-->
            <div
                class="flex flex-col w-full md:w-1/2 justify-center lg:items-start"
            >
                <h1
                    class="my-6 text-4xl md:text-6xl text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 via-purple-600 to-pink-600 font-extrabold leading-tight text-center md:text-left slide-in-bottom-h1"
                >
                    Improve your basketball skills with Hooplab
                </h1>
                <p
                    class="leading-relaxed text-lg md:text-xl mb-10 text-gray-600 text-center md:text-left slide-in-bottom-subtitle max-w-xl"
                >
                    Elevate your game with real-time stats, performance
                    analytics, and personalized training insights.
                </p>

                <p
                    class="text-indigo-600 font-semibold pb-6 text-center md:text-left fade-in text-sm uppercase tracking-wide"
                >
                    Download our app
                </p>
                <div
                    class="flex gap-4 w-full justify-center md:justify-start pb-16 lg:pb-0 fade-in"
                >
                    <a
                        href="#"
                        class="transform transition-all duration-300 hover:scale-105 hover:shadow-xl"
                    >
                        <img
                            src={appstore}
                            alt="Download on the App Store"
                            class="h-14 rounded-lg shadow-md"
                        />
                    </a>
                    <a
                        href="#"
                        class="transform transition-all duration-300 hover:scale-105 hover:shadow-xl"
                    >
                        <img
                            src={playstore}
                            alt="Get it on Google Play"
                            class="h-14 rounded-lg shadow-md"
                        />
                    </a>
                </div>
            </div>

            <!--Right Col-->
            <div
                class="w-full md:w-1/2 py-6 flex justify-center md:justify-end items-center"
            >
                <div class="relative">
                    <div
                        class="absolute inset-0 bg-gradient-to-r from-indigo-500 to-purple-500 rounded-3xl blur-2xl opacity-20 animate-pulse"
                    ></div>
                    <img
                        class="relative w-64 md:w-80 lg:w-96 slide-in-bottom rounded-2xl shadow-2xl transform hover:scale-105 transition-transform duration-300"
                        src={image2}
                        alt="App preview"
                    />
                </div>
            </div>
        </div>

        <!--Footer-->
        <div class="w-full pt-20 pb-8 text-sm text-center md:text-left fade-in">
            <a
                class="text-gray-400 hover:text-indigo-600 no-underline transition-colors duration-300"
                href="/">&copy; Hooplab 2025</a
            >
        </div>
    </div>
</div>
