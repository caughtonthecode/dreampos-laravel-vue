<template>
    <ul>
        <template v-for="item in sideBarData" :key="item.tittle">
            <li class="submenu-open">
                <h6 class="submenu-hdr">{{ item.tittle }}</h6>
                <ul>
                    <template v-for="menu in item.menu" :key="menu.menuValue">
                        <li
                            v-if="!menu.hasSubRoute"
                            :class="{ active: currentPath === menu.route }"
                        >
                            <Link v-if="menu.route" :to="menu.route">
                                <vue-feather :type="menu.icon"></vue-feather>
                                <span>{{ menu.menuValue }} </span>
                            </Link>
                        </li>
                        <li
                            v-else
                            :class="{
                                submenu: true,
                                subdrop: menu.showSubRoute,
                            }"
                        >
                            <a
                                href="javascript:void(0)"
                                :class="{
                                    subdrop: menu.showSubRoute,
                                    active: route_array[1] === menu.active_link,
                                }"
                                @click="expandSubMenus(menu)"
                            >
                                <vue-feather :type="menu.icon"></vue-feather>
                                <span>{{ menu.menuValue }}</span>
                                <span class="menu-arrow"></span>
                            </a>
                            <ul
                                :class="{
                                    'd-block': menu.showSubRoute,
                                    'd-none': !menu.showSubRoute,
                                }"
                            >
                                <template
                                    v-for="subMenu in menu.subMenus"
                                    :key="subMenu.id"
                                >
                                    <li
                                        :class="{
                                            active:
                                                currentPath ===
                                                subMenu.active_link,
                                        }"
                                    >
                                        <Link
                                            :to="subMenu.route"
                                            class="sub-active"
                                            :class="{
                                                'Link-active':
                                                    currentPath ===
                                                    subMenu.route,
                                            }"
                                        >
                                            {{ subMenu.menuValue }}
                                        </Link>
                                    </li>
                                </template>
                            </ul>
                        </li>
                        <li v-if="menu.hasSubRouteTwo ?? false" class="submenu">
                            <a
                                href="javascript:void(0);"
                                @click="openMenu(menu)"
                                :class="{
                                    subdrop: openMenuItem === menu,
                                    active: route_array[1] === menu.active_link,
                                }"
                            >
                                <vue-feather :type="menu.icon"></vue-feather
                                ><span>{{ menu.menuValue }}</span>
                                <span class="menu-arrow"></span>
                            </a>
                            <ul
                                :class="{
                                    'd-block': openMenuItem === menu,
                                    'd-none': openMenuItem !== menu,
                                }"
                            >
                                <li
                                    v-for="subMenus in menu.subMenus"
                                    :key="subMenus.menuValue"
                                >
                                    <template v-if="!subMenus.customSubmenuTwo">
                                        <Link :to="subMenus.route">{{
                                            subMenus.menuValue
                                        }}</Link>
                                    </template>
                                    <template
                                        v-else-if="subMenus.customSubmenuTwo"
                                    >
                                        <li class="submenu submenu-two">
                                            <a
                                                href="javascript:void(0);"
                                                @click="
                                                    openSubmenuOne(subMenus)
                                                "
                                                :class="{
                                                    subdrop:
                                                        openSubmenuOneItem ===
                                                        subMenus,
                                                }"
                                            >
                                                {{ subMenus.menuValue }}
                                                <span
                                                    class="menu-arrow inside-submenu"
                                                ></span>
                                            </a>
                                            <ul
                                                :class="{
                                                    'd-block':
                                                        openSubmenuOneItem ===
                                                        subMenus,
                                                    'd-none':
                                                        openSubmenuOneItem !==
                                                        subMenus,
                                                }"
                                            >
                                                <li
                                                    v-for="subMenuTwo in subMenus.subMenusTwo"
                                                    :key="subMenuTwo.menuValue"
                                                >
                                                    <Link
                                                        :to="subMenuTwo.route"
                                                        >{{
                                                            subMenuTwo.menuValue
                                                        }}</Link
                                                    >
                                                </li>
                                            </ul>
                                        </li>
                                    </template>
                                </li>
                            </ul>
                        </li>
                    </template>
                </ul>
            </li>
        </template>
    </ul>
</template>

<script>
import sideBarData from "@/assets/json/sidebar.json";
import { computed, ref } from "vue";
import { usePage } from "@inertiajs/vue3";

export default {
    setup() {
        const page = usePage();

        const currentPath = computed(() => page.url); // gives current URL like '/dashboard/admin'

        const route_array = ref(currentPath.value.split("/"));
        const openMenuItem = ref(null);
        const openSubmenuOneItem = ref(null);

        const sideBarDataRef = ref(sideBarData);

        function expandSubMenus(menu) {
            sideBarDataRef.value.forEach((item) => {
                item.menu.forEach((subMenu) => {
                    if (subMenu !== menu) subMenu.showSubRoute = false;
                });
            });
            menu.showSubRoute = !menu.showSubRoute;
        }

        function openMenu(menu) {
            openMenuItem.value = openMenuItem.value === menu ? null : menu;
        }

        function openSubmenuOne(subMenus) {
            openSubmenuOneItem.value =
                openSubmenuOneItem.value === subMenus ? null : subMenus;
        }

        return {
            currentPath,
            route_array,
            openMenuItem,
            openSubmenuOneItem,
            sideBarData: sideBarDataRef,
            expandSubMenus,
            openMenu,
            openSubmenuOne,
        };
    },
};
</script>
